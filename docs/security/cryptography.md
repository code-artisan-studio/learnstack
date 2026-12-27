---
title: Applied Cryptography
sidebar_position: 6
---

You do not need the mathematics. You need to choose the right tool, use it correctly and explain why. Most failures come from misuse, not from broken algorithms.

## Choose by need

| Need | Tool | Use |
|---|---|---|
| Detect accidental changes, or identify content | **Hash** | SHA-256 |
| Store passwords | **Password hash** | Argon2id. See [Authentication](./authentication.md#storing-passwords) |
| Prove a message is unchanged, with a **shared** key | **MAC** | HMAC-SHA-256 |
| Prove who made it, so that **anyone** can check | **Signature** | ECDSA, Ed25519 or RSA-PSS |
| Keep data secret | **Authenticated encryption** | AES-256-GCM |
| Protect data on the network | **TLS** | Version 1.3, or 1.2 at least |

Three quick distinctions:

- **Hashing cannot be reversed.** Encryption can, with the key.
- **Encoding is not security.** Anyone can decode Base64.
- **A plain hash does not prove who sent something.** An attacker can change the message and calculate a new hash. A MAC or signature needs a key.

## Shared keys and key pairs

| | Symmetric (shared key) | Asymmetric (key pair) |
|---|---|---|
| Keys | One secret key for both sides | A private key and a public key |
| Speed | Fast | Much slower |
| Main difficulty | Getting the key to both sides safely | Knowing whose public key it is |
| Good for | Large data | Signatures, and agreeing on a key |

Real systems use both. TLS uses key pairs to prove identity and agree on a key, then a fast shared key for the data.

## Encrypting data

**Authenticated encryption** hides the data and also detects changes to it. AES-GCM needs three things to go right:

1. A random 32-byte key, not a password.
2. A **new nonce for every message** with the same key. Repeating one breaks the protection.
3. The authentication tag must be checked. .NET does this and throws if it is wrong.

```csharp
public static class SecretBox
{
    private const int NonceSize = 12, TagSize = 16;

    /// <summary>The result holds the nonce, the tag and then the encrypted data.</summary>
    public static byte[] Encrypt(byte[] key, byte[] plaintext, string context)
    {
        byte[] result = new byte[NonceSize + TagSize + plaintext.Length];
        Span<byte> nonce = result.AsSpan(0, NonceSize);
        Span<byte> tag = result.AsSpan(NonceSize, TagSize);
        Span<byte> ciphertext = result.AsSpan(NonceSize + TagSize);

        RandomNumberGenerator.Fill(nonce);
        using var aes = new AesGcm(key, TagSize);
        aes.Encrypt(nonce, plaintext, ciphertext, tag, Encoding.UTF8.GetBytes(context));
        return result;
    }

    /// <summary>Throws when the key or context is wrong, or the data was changed.</summary>
    public static byte[] Decrypt(byte[] key, byte[] box, string context)
    {
        if (box.Length < NonceSize + TagSize) throw new CryptographicException("Data is too short.");

        ReadOnlySpan<byte> data = box;
        byte[] plaintext = new byte[box.Length - NonceSize - TagSize];
        using var aes = new AesGcm(key, TagSize);
        aes.Decrypt(data[..NonceSize], data[(NonceSize + TagSize)..],
            data.Slice(NonceSize, TagSize), plaintext, Encoding.UTF8.GetBytes(context));
        return plaintext;
    }
}
```

**What is the context for?** It is extra data that is protected but not hidden. If you use "tenant 1, record 7", nobody can copy the encrypted value into another tenant's record, because decrypting it there fails.

With random nonces, change the key well before 2³² messages. After that, the chance of a repeat becomes too high.

## Worked problem: verify a webhook

**Question:** a partner sends events to your public endpoint. How do you know that they are real?

Share a secret key with the partner. They send an HMAC of the message, and you calculate the same value. Signing the **time** as well stops an attacker from sending an old message again later.

```csharp
public class WebhookVerifier(byte[] key, TimeProvider clock)
{
    private static readonly TimeSpan Tolerance = TimeSpan.FromMinutes(5);

    public static string Sign(byte[] key, long unixSeconds, string body) => Convert.ToHexString(
        HMACSHA256.HashData(key, Encoding.UTF8.GetBytes($"{unixSeconds}.{body}")));

    public bool IsValid(long unixSeconds, string body, string signature)
    {
        long age = clock.GetUtcNow().ToUnixTimeSeconds() - unixSeconds;
        if (age > Tolerance.TotalSeconds || age < -Tolerance.TotalSeconds) return false;

        byte[] expected = Encoding.ASCII.GetBytes(Sign(key, unixSeconds, body));
        return CryptographicOperations.FixedTimeEquals(expected, Encoding.ASCII.GetBytes(signature));
    }
}
```

- Check the signature against the **raw body**, before parsing it. Reading and writing JSON again can change spaces or order.
- A message can still be repeated inside the five minutes. Save the event ID and ignore ones you have already handled.
- With HMAC, both sides have the same key, so either could have created the message. If you must prove **who** did, use a signature.

## Signatures

The private key signs and the public key checks. Use this when many parties must verify, such as for software releases and access tokens.

```csharp
public class SignedRelease
{
    public static byte[] Sign(ECDsa privateKey, byte[] file) =>
        privateKey.SignData(file, HashAlgorithmName.SHA256);

    public static bool IsAuthentic(ECDsa publicKey, byte[] file, byte[] signature) =>
        publicKey.VerifyData(file, signature, HashAlgorithmName.SHA256);
}
```

## The tests

```csharp
public class FixedClock(DateTimeOffset now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => now;
}

public class CryptographyTests
{
    private readonly byte[] _key = RandomNumberGenerator.GetBytes(32);
    private readonly byte[] _data = Encoding.UTF8.GetBytes("card ending 4242");

    [Fact]
    public void Encrypted_data_can_be_read_back_and_never_looks_the_same()
    {
        byte[] first = SecretBox.Encrypt(_key, _data, "tenant-1/record-7");
        byte[] second = SecretBox.Encrypt(_key, _data, "tenant-1/record-7");

        Assert.NotEqual(first, second);
        Assert.Equal(_data, SecretBox.Decrypt(_key, first, "tenant-1/record-7"));
    }

    [Fact]
    public void Changed_data_or_the_wrong_context_is_rejected()
    {
        byte[] box = SecretBox.Encrypt(_key, _data, "tenant-1/record-7");
        Assert.ThrowsAny<CryptographicException>(() => SecretBox.Decrypt(_key, box, "tenant-2/record-7"));

        for (int i = 0; i < box.Length; i++)
        {
            byte[] changed = [.. box];
            changed[i] ^= 1; // change a single bit
            Assert.ThrowsAny<CryptographicException>(() =>
                SecretBox.Decrypt(_key, changed, "tenant-1/record-7"));
        }
    }

    [Fact]
    public void Webhook_must_be_signed_and_recent()
    {
        var now = DateTimeOffset.FromUnixTimeSeconds(1_800_000_000);
        var verifier = new WebhookVerifier(_key, new FixedClock(now));
        long sent = now.ToUnixTimeSeconds() - 60, old = sent - 600;

        Assert.True(verifier.IsValid(sent, "paid:10", WebhookVerifier.Sign(_key, sent, "paid:10")));
        Assert.False(verifier.IsValid(sent, "paid:99", WebhookVerifier.Sign(_key, sent, "paid:10")));
        Assert.False(verifier.IsValid(old, "paid:10", WebhookVerifier.Sign(_key, old, "paid:10")));
        // An old signature with a new time does not work either.
        Assert.False(verifier.IsValid(sent, "paid:10", WebhookVerifier.Sign(_key, old, "paid:10")));
    }

    [Fact]
    public void Signature_is_checked_with_only_the_public_key()
    {
        using ECDsa privateKey = ECDsa.Create(ECCurve.NamedCurves.nistP256);
        using ECDsa publicKey = ECDsa.Create(privateKey.ExportParameters(includePrivateParameters: false));
        byte[] signature = SignedRelease.Sign(privateKey, _data);

        Assert.True(SignedRelease.IsAuthentic(publicKey, _data, signature));
        Assert.False(SignedRelease.IsAuthentic(publicKey, [.. _data, 0], signature));
    }
}
```

## How TLS works

1. The client says hello and offers its part of a key agreement.
2. The server answers with its part and its **certificate**, and signs the conversation to prove that it holds the matching private key.
3. The client checks that a trusted authority signed the certificate, that the name matches the site, and that it is still valid.
4. Both sides calculate the same shared key and use it to encrypt the data.

**Forward secrecy:** a new key is agreed for each connection. If the server's private key leaks later, old recorded traffic still cannot be read.

**Mutual TLS** adds a certificate for the client too. It is often used between services.

**What TLS does not do:** protect data once it arrives, or decide what the user may do.

## Data at rest

| Layer | Protects against | Does not protect against |
|---|---|---|
| Disk or storage encryption | A stolen disk | Anyone with access to the database |
| Database column or application encryption | A leaked backup, or a database administrator | A taken-over application |

Disk encryption is a good default, but it does not help when an attacker uses your application. For very sensitive fields, encrypt in the application and keep the key in a separate service. See [Secrets and Service Identity](./secrets-and-identity.md).

## Follow-up: quantum computers

A large quantum computer could break today's RSA and elliptic curve methods. AES-256 and SHA-256 are much less affected. Attackers can record traffic now and decrypt it later, so data that must stay secret for many years matters first.

NIST has published new standards, including ML-KEM for agreeing on keys and ML-DSA for signatures. The practical step is to know where you use cryptography, and to make algorithms easy to replace.

## Common mistakes

- **Inventing your own algorithm or protocol.**
- **Using AES in ECB mode.** Equal blocks look equal, so patterns show.
- **Encrypting without authentication**, so changes are not noticed.
- **Reusing a nonce.**
- **Storing the key next to the encrypted data.**
- **Turning off certificate checks** to make an error go away.
- **Using MD5 or SHA-1** for security.

## What to say in an interview

1. "We never need the password back, so I would hash it. We do need the card token back, so I would encrypt it."
2. "HMAC works when two parties share a key. For many verifiers, I would use a signature."
3. "The hard part is not the algorithm. It is where the key lives and how we replace it."

Previous: [Authorization](./authorization.md) · Next: [Secrets and Service Identity](./secrets-and-identity.md)
