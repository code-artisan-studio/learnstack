---
title: Design Secrets Storage and Rotation
sidebar_label: Secrets Storage and Rotation
sidebar_position: 6
---

This system keeps passwords, API keys and certificates for other services, and replaces them regularly. It is a small database with unusual demands: a leak is a disaster, losing a key loses the data, and hundreds of services cannot start without it.

For the basics, read [Secrets and Service Identity](../../security/secrets-and-identity.md) first.

## 1. Requirements

**The system must:**

- Store secrets with versions
- Let only approved services read each secret
- Rotate secrets with no downtime
- Record every read and change
- Recover from accidental deletion

**What matters most:**

- **Secrecy:** a stolen database, disk or backup reveals nothing
- **Durability:** a secret or key is never lost
- **Read availability** of 99.99%. Creating and changing secrets can be less available
- Reads take under 20 ms, for 99% of requests

**Say this early:** the safest secret is one that does not exist. Services that can use a managed identity should do so. This system is for what remains, such as partner API keys and older databases.

## 2. Estimates

Assume 10,000 tenants, 1 million secrets, and 100,000 running service instances. Each uses 10 secrets and refreshes them every 5 minutes.

| Quantity | Calculation | Decision |
|---|---|---|
| Normal reads | 1 million every 300 seconds = about 3,300 a second | A few servers are enough |
| Everything restarts within a minute | 1 million ÷ 60 = about 17,000 a second | Plan for this. It happens during an outage |
| Storage | 1 million × 10 versions × 5 KB = 50 GB | One database with replicas |
| Audit records | 3,300 a second × 500 bytes = about 140 GB a day | Larger than the secrets, so store it separately |

**What this tells us:** size is not the problem. The design is about protection, recovery and the restart peak.

## 3. API and data

```text
GET  /secrets/{name}                    -> value, version
GET  /secrets/{name}/versions/{n}       -> value
POST /secrets/{name}/versions           { value, expectedVersion } -> version
POST /secrets/{name}/rotate             -> 202
DELETE /secrets/{name}                  -> can be recovered for 30 days
```

`expectedVersion` stops two administrators from overwriting each other's change without noticing.

| Table | Main columns |
|---|---|
| `secrets` | `tenant_id`, `name`, `current_version`, `rotation_rule`, `deleted_at` |
| `versions` | `secret_id`, `version`, `encrypted_value`, `encrypted_data_key`, `key_version`, `status` |
| `policies` | `identity`, `secret`, `actions` |

**Names are not secret, but they are useful to an attacker.** Listing them needs its own permission.

## 4. High-level design

```text
Service + client library --(workload identity)--> Secret API (each region)
                                                     |
                    +----------------+---------------+--------------+
                    v                v                              v
                 Policies     Encrypted database                Audit log
                              (main + replicas)            (separate account)
                                     |
                                     v
                              Key service (HSM)

Rotation workers --> Secret API and target systems
```

**A read, step by step:**

1. The service proves who it is with a short-lived token from its platform. No password is needed, which solves the **secret zero** problem.
2. The API checks that this identity may read this secret.
3. It records the request in the audit log.
4. It reads the encrypted value, decrypts it in memory and returns it over TLS.
5. The client library keeps it **in memory only**, never on disk.

## 5. Deep dives

### Protecting the data with layers of keys

| Key | Protects | Where it lives |
|---|---|---|
| **Root key** | Tenant keys | Inside a hardware security module (HSM). It never leaves |
| **Tenant key** | Data keys of one tenant | Stored encrypted. Decrypted copies stay in memory for 5 minutes |
| **Data key** | One version of one secret | Stored encrypted, next to the value |

- A stolen database is useless without the root key.
- Changing a root key means encrypting 10,000 small tenant keys again, not every secret.
- Destroying a tenant's key makes all its secrets unreadable, including in backups.

Keeping tenant keys in memory reduces calls to the HSM. With 20 servers and 10,000 tenants, that is at most 200,000 calls every 5 minutes, or about 700 a second. It also lets reads continue for a few minutes if the HSM is unavailable.

**The trade-off:** a server that is taken over exposes the keys in its memory. So keep these servers separate from everything else, run very little on them, and allow no routine sign-in.

Use the tenant, secret name and version as the encryption **context**. Then nobody with database access can swap one encrypted value for another. See [envelope encryption](../../security/secrets-and-identity.md#worked-problem-envelope-encryption).

### Rotation that survives a crash

Rotation changes **two systems**: our storage and the target, such as a database. There is no shared transaction. If a worker crashes between them, services may receive a password that does not work.

The solution has three parts:

1. **Use two logins** and switch between them, so the current one always works.
2. **Save the progress** after each step.
3. **Make each step safe to repeat**, because a crash can happen just before the progress is saved.

```csharp
public enum Step { Start, Apply, Test, Promote, WaitForReaders, DisableOld }

public record Credential(string Login, string Password);

/// <summary>Saved in one write. Services read only Current.</summary>
public record RotationState(Step Step, Credential Current, string OtherLogin, Credential? Pending = null);

public interface IStateStore
{
    RotationState Load();
    void Save(RotationState state);
}

public interface ITarget
{
    void SetPassword(string login, string password);
    bool CanSignIn(Credential credential);
    bool WasUsedRecently(string login);
}

public class Rotation(IStateStore store, ITarget target)
{
    /// <summary>Does one step. Returns true when the whole rotation is finished.</summary>
    public bool RunStep()
    {
        RotationState state = store.Load();

        switch (state.Step)
        {
            case Step.Start:
                // Save the new password before using it, so it cannot be lost.
                var pending = new Credential(state.OtherLogin, NewPassword());
                store.Save(state with { Step = Step.Apply, Pending = pending });
                return false;

            case Step.Apply:
                target.SetPassword(state.Pending!.Login, state.Pending.Password);
                store.Save(state with { Step = Step.Test });
                return false;

            case Step.Test:
                if (!target.CanSignIn(state.Pending!))
                    throw new InvalidOperationException("The new password does not work.");
                store.Save(state with { Step = Step.Promote });
                return false;

            case Step.Promote:
                // From now on, services receive the new credential.
                store.Save(new RotationState(Step.WaitForReaders, state.Pending!, state.Current.Login));
                return false;

            case Step.WaitForReaders:
                if (!target.WasUsedRecently(state.OtherLogin))
                    store.Save(state with { Step = Step.DisableOld });
                return false;

            case Step.DisableOld:
                target.SetPassword(state.OtherLogin, NewPassword()); // nobody knows this one
                store.Save(state with { Step = Step.Start });
                return true;

            default:
                throw new InvalidOperationException($"Unknown step: {state.Step}");
        }
    }

    private static string NewPassword() => Convert.ToBase64String(RandomNumberGenerator.GetBytes(32));
}
```

**The rule that must always hold:** the credential that services receive works on the target. The old login is disabled only after the logs show that nobody uses it.

This test stops the worker at **every possible point**, starts it again, and checks the rule each time:

```csharp
public class Crash : Exception;

/// <summary>Both systems in memory. Stops just before or just after a chosen change.</summary>
public class FakeWorld(int crashAt) : IStateStore, ITarget
{
    private readonly Dictionary<string, string> _passwords = new() { ["app_a"] = "old", ["app_b"] = "unused" };
    private RotationState _state = new(Step.Start, new Credential("app_a", "old"), "app_b");
    private int _point;

    public bool OldLoginInUse { get; set; }
    public RotationState Load() => _state;
    public void Save(RotationState state) => Change(() => _state = state);
    public void SetPassword(string login, string password) => Change(() => _passwords[login] = password);
    public bool CanSignIn(Credential c) => _passwords[c.Login] == c.Password;
    public bool WasUsedRecently(string login) => OldLoginInUse;

    private void Change(Action action)
    {
        if (_point++ == crashAt) throw new Crash();
        action();
        if (_point++ == crashAt) throw new Crash();
    }
}

public class RotationTests
{
    [Fact]
    public void Services_can_always_sign_in_wherever_the_worker_stops()
    {
        for (int crashAt = 0; crashAt < 20; crashAt++)
        {
            var world = new FakeWorld(crashAt);
            var old = new Credential("app_a", "old");

            // Trust the saved state, because a crash can hide the last return value.
            for (int i = 0; i < 20 && !IsFinished(world.Load()); i++)
            {
                try { new Rotation(world, world).RunStep(); }
                catch (Crash) { /* a new worker continues */ }

                Assert.True(world.CanSignIn(world.Load().Current));
            }

            Assert.True(IsFinished(world.Load()));
            Assert.False(world.CanSignIn(old));
        }

        static bool IsFinished(RotationState state) => state is { Step: Step.Start, Current.Login: "app_b" };
    }

    [Fact]
    public void The_old_login_keeps_working_while_it_is_in_use()
    {
        var world = new FakeWorld(crashAt: -1) { OldLoginInUse = true };
        var rotation = new Rotation(world, world);

        for (int i = 0; i < 10; i++) Assert.False(rotation.RunStep());

        Assert.Equal("app_b", world.Load().Current.Login);
        Assert.True(world.CanSignIn(new Credential("app_a", "old")));
    }
}
```

In a real system, also:

- **Allow only one worker for each secret**, with a claim that expires. Give each step a time limit shorter than the claim, so that a slow worker cannot act after another has taken over.
- **Alert when a step does not finish**, especially `WaitForReaders`. It means that some service is not refreshing its secrets.
- **Save when the last rotation finished**, and let the scheduler use that to decide when to start the next one.
- **Spread rotations out.** Never rotate every secret at the same moment.

An even better option is a **short-lived credential**, created for each service instance and removed after an hour. There is nothing to rotate. The cost is that the target must support it, and that this system must be available all the time.

### Staying available

Services depend on this system to start. Use several layers:

| Layer | What it handles |
|---|---|
| Copy in the memory of each service | A short outage. Running services continue with their last value |
| Several zones, and replicas in each region | Losing a server, zone or main database |
| Spare capacity and random refresh times | The restart peak of 17,000 reads a second |

**Do not let the client stop working when a refresh fails.** Keep the last value and try again later. If the target rejects a password, refresh at once, but limit how often, so that a wrong password does not cause a flood.

**Watch for circular dependencies.** If the database behind this system needs a password stored in this system, it can never start after a full outage. Write down the start order, and practice it.

### Taking access away

Removing a service from the policy stops **future** reads. It does not make the service forget what it has already read.

**The only real way to take back a secret is to rotate it.** So when a service is compromised, use the audit log to list every secret it read, and rotate them all.

## 6. Failures and operations

| What fails | What happens |
|---|---|
| Main database | Reads continue from replicas. Changes and rotations wait |
| HSM | Reads continue until the keys in memory expire, then fail. Use a second HSM in another zone |
| Audit log | Save records in a durable local queue. If that fills, refuse reads |
| A bad secret value is saved | Go back to the previous version |
| A secret is deleted by mistake | Recover it within 30 days |

**Audit every read:** who, which secret, which version, when and from where. **Never record the value.** Raise an alert when:

- A service reads a secret for the first time
- One identity reads many different secrets
- Someone reads a **trap secret**, which no real service uses

**Protect the operators' path too:**

- Administrators can manage policies without being able to read values.
- Destroying a key needs two people and a waiting period.
- Emergency access is recorded and alerts others.

**Test your backups.** Practice restoring the database **and** the keys together, because one is useless without the other. An old backup also contains old passwords, so expect to rotate after using it.

## Likely follow-ups

| Question | Answer |
|---|---|
| Why not environment variables or an encrypted file? | They have no audit, no quick rotation and no separate access rules |
| How do secrets reach many regions? | Copy the encrypted data. Each region has its own HSM that can decrypt the tenant keys |
| A replica returns the old version after a rotation? | That is safe, because the old login still works until nobody uses it |
| A secret appears in a public repository? | Rotate it now, check the audit logs of the target for misuse, then block such commits |
| What about certificates? | The same process, but replace them automatically when a third of their life is left |

## Summary to say aloud

"Values are encrypted in layers, with the root key inside an HSM, so a stolen database reveals nothing. Services sign in with their platform identity and keep secrets only in memory. Rotation uses two logins and small steps that are safe to repeat, so the current one always works. Removing access does not undo a read, so after a compromise I would rotate everything that service has read."

Previous: [Authorization Service](./Authorization%20Service.md) · Next: [AI Assistant over Company Data](./AI%20Assistant.md)
