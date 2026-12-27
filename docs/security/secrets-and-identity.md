---
title: Secrets, Keys and Service Identity
sidebar_label: Secrets and Service Identity
sidebar_position: 7
---

Services need to prove who they are, to databases, queues and each other. The best secret is one that does not exist. When you do need one, plan how to store it, replace it and respond when it leaks.

## Prefer an identity to a secret

| Option | How it works | Verdict |
|---|---|---|
| Password in code or a config file | Everyone with the code has it, forever | Never |
| Secret in a vault | Stored safely, read at run time | Good, when you must have a secret |
| **Managed identity** | The cloud platform gives the service short-lived tokens | **Best inside one cloud** |
| **Workload identity federation** | The service swaps a token from its own platform for a cloud token | **Best between platforms**, such as a build pipeline and a cloud |
| **Mutual TLS** | Both sides show a certificate | Good between services, if certificates renew automatically |

A vault alone leaves a question: what does the service use to sign in to the vault? This is the **secret zero** problem. A managed identity solves it, because the platform already knows which service is running.

## How a managed identity works

1. You give the service an identity and allow that identity to read one database.
2. At run time, the service asks a local address provided by the platform for a token.
3. The platform returns a short-lived token for that identity.
4. The database checks the token and the identity's rights.

No secret is stored, and tokens expire without any work from you.

**The weak point is that local address.** If an attacker can make your service send a request to it, they may get a token. This is one reason to stop [server-side request forgery](./secure-coding.md#server-side-request-forgery).

## Service-to-service calls

Authenticate **and** authorize each call:

- **Who is calling?** A token or client certificate proves the service.
- **May it do this?** The billing service can read orders but not delete them.
- **For which user?** When acting for a user, pass a token that shows both the user and the service. Otherwise you create a confused deputy.

## Storing secrets

- Use a vault, with separate ones for test and production.
- Give each service access to only its own secrets.
- Log every read, and alert on unusual ones.
- Scan code and build logs for secrets. Block them **before** a commit is accepted.

**If a secret reaches a repository, replace it.** Deleting the commit is not enough, because copies and history remain.

Environment variables are better than code, but they can appear in crash reports and in the settings of child processes.

## Worked problem: rotate a password with no downtime

**Question:** replace a database password while the service keeps running.

If you change the only password, every server using the old one fails at once. **Have two valid credentials for a short time:**

| Step | Action | Credentials that work |
|---|---|---|
| 1 | Services use login A | A and B |
| 2 | Give login B a new password | A and B |
| 3 | Put B in the vault | A and B |
| 4 | Wait until every server uses B. **Check the logs** | A and B |
| 5 | Change the password of A, so the old one stops working | B |

Next time, swap the roles.

Details to mention:

- Services must read the secret again, on a timer or after a failed sign-in. Loading it only at startup means a restart is needed.
- Existing connections may stay open with the old login. Limit how long connections live.
- Step 4 matters most. Ending the old credential without checking is the usual cause of an outage.
- **Automate it**, then run it often. A process used once a year will fail when you need it.

## Worked problem: envelope encryption

**Question:** encrypt millions of records, with the main key kept in a key management service.

Calling that service for every record would be slow and costly, and it accepts only small inputs. **Encrypt the data with a data key, then encrypt the data key with the main key:**

- The **data key** is random and encrypts one record or file.
- The **main key** never leaves the key service. It only encrypts data keys.
- Store the encrypted data key next to the data.

This code uses `SecretBox` from [Applied Cryptography](./cryptography.md#encrypting-data):

```csharp
public record WrappedKey(int Version, byte[] Value);

/// <summary>Stands for a key management service. The main keys never leave it.</summary>
public interface IKeyService
{
    WrappedKey Wrap(byte[] dataKey);
    byte[] Unwrap(WrappedKey wrapped);
}

public record Envelope(WrappedKey Key, byte[] Data);

public class EnvelopeEncryption(IKeyService keys)
{
    public Envelope Encrypt(byte[] plaintext, string context)
    {
        byte[] dataKey = RandomNumberGenerator.GetBytes(32);
        try
        {
            return new Envelope(keys.Wrap(dataKey), SecretBox.Encrypt(dataKey, plaintext, context));
        }
        finally
        {
            CryptographicOperations.ZeroMemory(dataKey);
        }
    }

    public byte[] Decrypt(Envelope envelope, string context)
    {
        byte[] dataKey = keys.Unwrap(envelope.Key);
        try
        {
            return SecretBox.Decrypt(dataKey, envelope.Data, context);
        }
        finally
        {
            CryptographicOperations.ZeroMemory(dataKey);
        }
    }

    /// <summary>Moves a record to the newest main key without touching its data.</summary>
    public Envelope Rewrap(Envelope envelope)
    {
        byte[] dataKey = keys.Unwrap(envelope.Key);
        try
        {
            return envelope with { Key = keys.Wrap(dataKey) };
        }
        finally
        {
            CryptographicOperations.ZeroMemory(dataKey);
        }
    }
}
```

**Changing the main key is cheap**, because only the small data keys are encrypted again, not terabytes of data. Each wrapped key stores its version, so old and new records can both be read during the change.

If a **data key** or the plaintext may have leaked, wrapping it again does not help. You must encrypt that data again with a new data key.

```csharp
public class FakeKeyService : IKeyService
{
    private readonly Dictionary<int, byte[]> _mainKeys = [];
    private int _current;

    public FakeKeyService() => Rotate();
    public void Rotate() => _mainKeys[++_current] = RandomNumberGenerator.GetBytes(32);
    public void Destroy(int version) => _mainKeys.Remove(version);

    public WrappedKey Wrap(byte[] dataKey) =>
        new(_current, SecretBox.Encrypt(_mainKeys[_current], dataKey, "data-key"));

    public byte[] Unwrap(WrappedKey wrapped) =>
        _mainKeys.TryGetValue(wrapped.Version, out byte[]? key)
            ? SecretBox.Decrypt(key, wrapped.Value, "data-key")
            : throw new CryptographicException("This key no longer exists.");
}

public class EnvelopeEncryptionTests
{
    private readonly FakeKeyService _keys = new();
    private readonly byte[] _data = Encoding.UTF8.GetBytes("private");

    [Fact]
    public void Records_stay_readable_while_the_main_key_changes()
    {
        var encryption = new EnvelopeEncryption(_keys);
        Envelope old = encryption.Encrypt(_data, "tenant-1");

        _keys.Rotate();
        Assert.Equal(_data, encryption.Decrypt(old, "tenant-1"));

        Envelope moved = encryption.Rewrap(old);
        _keys.Destroy(version: 1);

        Assert.Equal(2, moved.Key.Version);
        Assert.Same(old.Data, moved.Data); // the data itself was not touched
        Assert.Equal(_data, encryption.Decrypt(moved, "tenant-1"));
        Assert.Throws<CryptographicException>(() => encryption.Decrypt(old, "tenant-1"));
    }

    [Fact]
    public void Every_record_has_its_own_key_and_context()
    {
        var encryption = new EnvelopeEncryption(_keys);
        Envelope first = encryption.Encrypt(_data, "tenant-1");
        Envelope second = encryption.Encrypt(_data, "tenant-2");

        Assert.ThrowsAny<CryptographicException>(() =>
            encryption.Decrypt(second with { Key = first.Key }, "tenant-2"));
        Assert.ThrowsAny<CryptographicException>(() => encryption.Decrypt(first, "tenant-2"));
    }
}
```

### Deleting data by deleting its key

If each customer has their own main key, destroying it makes all their data unreadable, including in backups. This is called **crypto-shredding**. It also means that losing a key loses the data, so protect keys against accidental deletion.

## Follow-up: a key has leaked

1. **Replace and revoke.** Issue a new key, move services to it and turn off the old one. If it is being misused now, turn it off first and accept the outage.
2. **Investigate.** Use audit logs to see where it was used, and by whom.
3. **Look for more.** The attacker may have created other accounts or keys.
4. **Prevent it.** Ask how it leaked, and whether an identity could replace the secret.

## Common mistakes

- **One shared secret for many services.** You cannot tell who used it, and replacing it affects them all.
- **Secrets that never expire.**
- **Showing secrets in logs**, error messages or build output.
- **A key service with no plan for an outage.** Cache unwrapped keys in memory for a short time, and accept the trade-off.

## What to say in an interview

1. "I would use a managed identity, so there is no secret to store or rotate."
2. "To rotate with no downtime, both credentials must work until the logs show that nobody uses the old one."
3. "With envelope encryption, changing the main key means wrapping small keys again, not encrypting all the data again."

Previous: [Applied Cryptography](./cryptography.md) · Next: [Secure Coding](./secure-coding.md)
