---
title: Authentication
sidebar_position: 3
---

Authentication answers "who are you?". It covers how users prove their identity, and how the server remembers them on later requests.

## Ways to prove identity

| Type | Examples |
|---|---|
| Something you **know** | Password, PIN |
| Something you **have** | Phone, security key |
| Something you **are** | Fingerprint, face |

**Multi-factor authentication (MFA)** uses two different types. A password and a security question are both things you know, so together they are still one factor.

| Method | Resists phishing? | Notes |
|---|---|---|
| Text message code | No | Better than nothing, but a phone number can be taken over |
| Authenticator app code | No | A fake site can ask for the code and use it at once |
| Push approval | No | Users may accept out of habit. Showing a number to match helps |
| **Passkey or security key** | **Yes** | The browser ties the sign-in to the real domain |

### How passkeys work

1. When you register, the device creates a key pair for that site. The site stores only the **public** key.
2. When you sign in, the site sends a random challenge.
3. The device signs it with the private key, after you unlock it.
4. The site checks the signature with the public key.

There is no shared secret to steal from the server. A fake domain cannot use the key, because the browser only offers it to the real one.

## Storing passwords

Passwords must be **hashed, not encrypted**. Encryption can be reversed by anyone who gets the key. A server never needs the original password, so it should not be able to recover it.

| Need | How |
|---|---|
| Slow to guess | A slow algorithm made for passwords. Never plain SHA-256 |
| Equal passwords look different | A random **salt** for each user, stored next to the hash |
| Can be made stronger later | Store the settings with the hash |

OWASP recommends **Argon2id** first. PBKDF2 with SHA-256 and 600,000 iterations is also accepted, and .NET includes it:

```csharp
public static class PasswordHasher
{
    private const int Iterations = 600_000;
    private const int SaltSize = 16;
    private const int HashSize = 32;

    public static string Hash(string password) => Hash(password, Iterations);

    public static string Hash(string password, int iterations)
    {
        byte[] salt = RandomNumberGenerator.GetBytes(SaltSize);
        byte[] hash = Derive(password, salt, iterations);
        return $"{iterations}.{Convert.ToBase64String(salt)}.{Convert.ToBase64String(hash)}";
    }

    public static bool Verify(string password, string stored, out bool needsUpgrade)
    {
        string[] parts = stored.Split('.');
        int iterations = int.Parse(parts[0]);
        byte[] salt = Convert.FromBase64String(parts[1]);
        byte[] expected = Convert.FromBase64String(parts[2]);

        needsUpgrade = iterations < Iterations;
        byte[] actual = Derive(password, salt, iterations);
        return CryptographicOperations.FixedTimeEquals(actual, expected);
    }

    private static byte[] Derive(string password, byte[] salt, int iterations) =>
        Rfc2898DeriveBytes.Pbkdf2(password, salt, iterations, HashAlgorithmName.SHA256, HashSize);
}
```

- **`FixedTimeEquals`** takes the same time wherever the values differ, so the response time reveals nothing.
- **`needsUpgrade`** lets you hash again with stronger settings after a successful sign-in, which is the only time you have the password.

In a real product, use a tested library such as ASP.NET Core Identity, or a managed identity service.

### Password rules

Current NIST guidance (SP 800-63B-4) may differ from what you are used to:

- At least 15 characters when the password is the only factor
- Block common and leaked passwords
- **Do not** require mixtures of character types
- **Do not** force regular changes. Force one when there is evidence of a leak

## Remembering the user: sessions or tokens

| | Server session | Self-contained token (such as a JWT) |
|---|---|---|
| What the client holds | A random ID | Signed data about the user |
| Checking it | Look it up in a store | Check the signature locally |
| Cancel at once | **Easy:** delete it | **Hard:** valid until it expires |
| Many services | All need the store | Each one can check it alone |
| Good for | Web applications | Calls between APIs |

**A sensible default:** use a session cookie between the browser and your site, and short-lived tokens between services.

A JWT is **signed, not encrypted**. Anyone holding it can read its contents, so never put secrets in it.

### A server session

```csharp
public class SessionStore(TimeProvider clock)
{
    private record Session(string UserId, DateTimeOffset ExpiresAt);

    private static readonly TimeSpan Lifetime = TimeSpan.FromHours(8);
    private readonly ConcurrentDictionary<string, Session> _sessions = new();

    /// <summary>Returns the token for the cookie. Only its hash is stored.</summary>
    public string Create(string userId)
    {
        string token = Base64Url.EncodeToString(RandomNumberGenerator.GetBytes(32));
        _sessions[HashOf(token)] = new Session(userId, clock.GetUtcNow() + Lifetime);
        return token;
    }

    public string? FindUser(string token)
    {
        string key = HashOf(token);
        if (!_sessions.TryGetValue(key, out Session? session)) return null;
        if (session.ExpiresAt > clock.GetUtcNow()) return session.UserId;

        _sessions.TryRemove(key, out _);
        return null;
    }

    public void Revoke(string token) => _sessions.TryRemove(HashOf(token), out _);

    public void RevokeAll(string userId)
    {
        foreach (var (key, session) in _sessions)
            if (session.UserId == userId) _sessions.TryRemove(key, out _);
    }

    private static string HashOf(string token) =>
        Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(token)));
}
```

**Why is fast SHA-256 fine here, but not for passwords?** The token is 32 random bytes, so guessing it is not possible. Passwords are chosen by people, so they can be guessed.

**Why store only the hash?** If the session store leaks, the attacker cannot use what is in it.

### Cookie settings

| Setting | Protects against |
|---|---|
| `HttpOnly` | A script on the page reading the cookie |
| `Secure` | Sending it without HTTPS |
| `SameSite=Lax` or `Strict` | Many cross-site request forgery attacks |
| `__Host-` name prefix | Another subdomain setting the cookie |

Avoid keeping tokens in `localStorage`, because any script on the page can read them.

## The tests

```csharp
public class ManualClock : TimeProvider
{
    private DateTimeOffset _now = new(2026, 1, 1, 0, 0, 0, TimeSpan.Zero);
    public override DateTimeOffset GetUtcNow() => _now;
    public void Advance(TimeSpan time) => _now += time;
}

public class AuthenticationTests
{
    [Fact]
    public void Password_is_verified_and_salted()
    {
        string first = PasswordHasher.Hash("correct horse battery");
        string second = PasswordHasher.Hash("correct horse battery");

        Assert.NotEqual(first, second); // a different salt each time
        Assert.True(PasswordHasher.Verify("correct horse battery", first, out bool upgrade));
        Assert.False(upgrade);
        Assert.False(PasswordHasher.Verify("Correct horse battery", first, out _));
    }

    [Fact]
    public void Old_settings_still_work_but_ask_for_an_upgrade()
    {
        string old = PasswordHasher.Hash("secret", iterations: 10_000);

        Assert.True(PasswordHasher.Verify("secret", old, out bool upgrade));
        Assert.True(upgrade);
    }

    [Fact]
    public void Session_ends_when_it_expires()
    {
        var clock = new ManualClock();
        var sessions = new SessionStore(clock);
        string token = sessions.Create("sam");

        Assert.Equal("sam", sessions.FindUser(token));
        clock.Advance(TimeSpan.FromHours(8));
        Assert.Null(sessions.FindUser(token));
    }

    [Fact]
    public void Revoking_all_sessions_affects_only_that_user()
    {
        var sessions = new SessionStore(new ManualClock());
        string laptop = sessions.Create("sam"), phone = sessions.Create("sam");
        string other = sessions.Create("kim");

        sessions.RevokeAll("sam");

        Assert.Null(sessions.FindUser(laptop));
        Assert.Null(sessions.FindUser(phone));
        Assert.Equal("kim", sessions.FindUser(other));
        Assert.Null(sessions.FindUser("made-up"));
    }
}
```

## Attacks and defenses

| Attack | What happens | Defense |
|---|---|---|
| **Credential stuffing** | Passwords leaked from other sites are tried here | MFA, leaked password checks, [rate limits](../low-level-design/rate-limiter.md) |
| **Password spraying** | One common password is tried on many accounts | Alerts across accounts, blocking common passwords |
| **Phishing** | A fake site collects the password | Passkeys |
| **Session fixation** | The attacker sets the session ID before sign-in | Create a **new** session at sign-in |
| **Session theft** | A stolen cookie is used elsewhere | Short lifetimes, a new sign-in for sensitive actions |
| **User enumeration** | Different messages reveal which accounts exist | Use the same message and similar timing for both cases |

For timing, run the password hash even when the user does not exist. Otherwise a fast answer reveals that there is no such account.

## Follow-up: password reset

The reset flow is a second way into the account, so it needs the same care:

1. Always answer "If this account exists, we sent an email."
2. Send a random token that works **once** and expires soon. Store only its hash.
3. After the change, end all other sessions and tell the user.
4. Do not skip MFA because the password was reset.

## Common mistakes

- **Encrypting passwords**, or hashing them with a fast algorithm.
- **Using `Random` for tokens.** Use `RandomNumberGenerator`.
- **Long-lived tokens with no way to cancel them.**
- **Writing tokens or passwords to logs.**
- **Building your own sign-in system** when a trusted one is available.

## What to say in an interview

1. "I would use an existing identity provider. If I must store passwords, I would use Argon2id with a salt for each user."
2. "Sessions are easy to cancel. Tokens are easy to check anywhere. For a browser, I prefer a session cookie."
3. "Codes can be phished. Passkeys cannot, because they are tied to the domain."

Previous: [Principles and Threat Modeling](./threat-modeling.md) · Next: [OAuth 2.0 and OpenID Connect](./oauth-openid-connect.md)
