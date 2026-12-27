---
title: OAuth 2.0 and OpenID Connect
sidebar_position: 4
---

OAuth 2.0 lets an application act for a user **without seeing the user's password**. OpenID Connect adds a standard way to sign the user in.

- **OAuth 2.0** is about access: "this app may read my calendar."
- **OpenID Connect (OIDC)** is about identity: "this user is Sam."

## The roles

| Role | Example |
|---|---|
| **Resource owner** | The user |
| **Client** | The application that wants access |
| **Authorization server** | The identity provider, such as Microsoft Entra ID |
| **Resource server** | The API that holds the data |

A **public client**, such as a mobile app or code in a browser, cannot keep a secret. A **confidential client**, such as a web server, can.

## The three tokens

| Token | For | Who reads it | Typical lifetime |
|---|---|---|---|
| **ID token** | Telling the client who signed in | The client | Short |
| **Access token** | Calling an API | The API | Minutes to about an hour |
| **Refresh token** | Getting new access tokens | The authorization server | Longer |

**Never send an ID token to an API as proof of access.** It was made for the client, not for the API.

## Authorization code flow with PKCE

This is the flow to know. It works for web, mobile and browser applications.

| Step | What happens |
|---|---|
| 1 | The client creates a random **code verifier** and a random **state**, and keeps both |
| 2 | It sends the browser to the authorization server with the state and a **hash** of the verifier, called the code challenge |
| 3 | The user signs in and agrees |
| 4 | The server sends the browser back with a short-lived **code** and the same state |
| 5 | The client checks the state, then sends the code **and the original verifier** directly to the server |
| 6 | The server hashes the verifier and compares it with the challenge from step 2. If they match, it returns the tokens |

**Why a code, and not the tokens straight away?** Step 4 passes through the browser, where URLs can end up in history and logs. The code is useless alone, and the tokens travel in a direct request.

**What does PKCE add?** If an attacker steals the code, they still do not have the verifier, so they cannot exchange it.

**What does state add?** It proves that the answer belongs to a request this browser started. Without it, an attacker could finish a sign-in in your browser with **their** account.

```csharp
public record AuthorizationRequest(string State, string CodeVerifier, string CodeChallenge)
{
    public static AuthorizationRequest Create()
    {
        string verifier = RandomText();
        return new AuthorizationRequest(RandomText(), verifier, ChallengeFor(verifier));
    }

    // The S256 method from RFC 7636.
    public static string ChallengeFor(string verifier) =>
        Base64Url.EncodeToString(SHA256.HashData(Encoding.ASCII.GetBytes(verifier)));

    public bool Matches(string returnedState) => CryptographicOperations.FixedTimeEquals(
        Encoding.UTF8.GetBytes(State), Encoding.UTF8.GetBytes(returnedState));

    private static string RandomText() =>
        Base64Url.EncodeToString(RandomNumberGenerator.GetBytes(32));
}
```

This shows what happens inside. In a real application, use a certified library.

## Which flow should I use?

| Situation | Flow |
|---|---|
| A user signs in, on any kind of app | Authorization code with PKCE |
| One service calls another, with no user | Client credentials, or a [managed identity](./secrets-and-identity.md) |
| A TV or command-line tool with no browser | Device code |
| An API calls another API for the user | On-behalf-of, or token exchange |

Two older flows should not be used in new systems. The **implicit** flow returns tokens through the browser. The **password** flow gives the user's password to the application.

The **device code** flow also needs care. Attackers start a sign-in themselves, then trick a user into entering the code. Block this flow where it is not needed.

## Checking an access token in an API

A valid signature alone is **not enough**. Check all of these:

| Check | Why |
|---|---|
| **Signature**, with the provider's public key | It was not changed |
| **Algorithm** is one you expect | Stops the attacker from choosing a weak one |
| **Issuer** (`iss`) | It came from the provider you trust |
| **Audience** (`aud`) | It was made for **your** API, not another one |
| **Expiry** (`exp`) | It is still valid |
| **Scope or role** | It allows this action |
| **Tenant**, in a multi-tenant system | The customer is allowed, and matches the data |

Forgetting the audience is a classic mistake. A token given to a harmless app could then be used against your API.

```csharp
public class AccessTokenValidator(string issuer, string audience, SecurityKey publicKey)
{
    private readonly JsonWebTokenHandler _handler = new();

    /// <summary>Returns the user's ID, or null when the token or its scope is not acceptable.</summary>
    public async Task<string?> ValidateAsync(string token, string requiredScope)
    {
        TokenValidationResult result = await _handler.ValidateTokenAsync(token, new TokenValidationParameters
        {
            ValidIssuer = issuer,
            ValidAudience = audience,
            IssuerSigningKey = publicKey,
            ValidAlgorithms = [SecurityAlgorithms.RsaSha256],
            ClockSkew = TimeSpan.FromMinutes(1)
        });

        if (!result.IsValid) return null;

        string scopes = result.Claims.TryGetValue("scp", out object? value) ? value.ToString()! : "";
        bool hasScope = scopes.Split(' ').Contains(requiredScope);
        return hasScope && result.Claims.TryGetValue("sub", out object? user) ? user.ToString() : null;
    }
}
```

This uses the `Microsoft.IdentityModel.JsonWebTokens` package. The scope claim is `scp` in Microsoft Entra ID and `scope` in many others. ASP.NET Core does these steps for you with `AddJwtBearer`, and also downloads the provider's keys and handles key changes.

## The tests

```csharp
public class OAuthTests
{
    private const string Issuer = "https://login.example.com", Api = "api://alerts";
    private static readonly RsaSecurityKey Key = new(RSA.Create(2048));
    private readonly AccessTokenValidator _validator = new(Issuer, Api, Key);

    private static string Token(string issuer = Issuer, string audience = Api,
        string scope = "alerts.read", int expiresInMinutes = 10, SecurityKey? key = null) =>
        new JsonWebTokenHandler().CreateToken(new SecurityTokenDescriptor
        {
            Issuer = issuer,
            Audience = audience,
            NotBefore = DateTime.UtcNow.AddHours(-1),
            Expires = DateTime.UtcNow.AddMinutes(expiresInMinutes),
            Claims = new Dictionary<string, object> { ["sub"] = "sam", ["scp"] = scope },
            SigningCredentials = new SigningCredentials(key ?? Key, SecurityAlgorithms.RsaSha256)
        });

    [Fact]
    public void Challenge_matches_the_example_in_the_standard() => Assert.Equal(
        "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM",
        AuthorizationRequest.ChallengeFor("dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"));

    [Fact]
    public void State_must_match()
    {
        AuthorizationRequest request = AuthorizationRequest.Create();

        Assert.True(request.Matches(request.State));
        Assert.False(request.Matches(AuthorizationRequest.Create().State));
    }

    [Fact]
    public async Task Accepts_a_valid_token() =>
        Assert.Equal("sam", await _validator.ValidateAsync(Token(), "alerts.read"));

    [Fact]
    public async Task Rejects_every_kind_of_wrong_token()
    {
        string valid = Token();
        string[] wrong =
        [
            Token(issuer: "https://evil.example.com"),
            Token(audience: "api://another-api"),
            Token(scope: "alerts.readonly"),
            Token(expiresInMinutes: -5),
            Token(key: new RsaSecurityKey(RSA.Create(2048))),
            valid[..valid.LastIndexOf('.')] + ".", // signature removed
            "not a token"
        ];

        foreach (string token in wrong)
            Assert.Null(await _validator.ValidateAsync(token, "alerts.read"));
    }
}
```

## Scopes are not the whole answer

A scope says what the **application** may do for the user. It does not say what the **user** may do.

If an app has `files.read`, the API must still check that this user can read this file. You need both checks. See [Authorization](./authorization.md).

## Browser applications

Tokens held by code in the browser can be stolen by any harmful script on the page. A safer design is a **backend for frontend**: your server does the OAuth flow and keeps the tokens, and the browser gets only an `HttpOnly` session cookie. See [the BFF pattern](../FrontEnd/react/Data%20Flow%20&%20Management/bff-pattern.md).

## Refresh tokens

A refresh token is valuable, because it keeps working for a long time.

- **Rotate it:** each use returns a new one and cancels the old one.
- **Detect reuse:** if an old one is used again, someone may have stolen it. Cancel the whole family.
- **Bind it** to the client's key where possible, so that a stolen copy is useless.

## Common mistakes

- **Treating OAuth as sign-in.** An access token does not prove who is at the keyboard. Use OIDC.
- **Allowing patterns in redirect addresses.** Compare the whole address exactly, or attackers can send codes to themselves.
- **Asking for every scope** at the first sign-in.
- **Identifying users by email address.** It can change or be reused. Use the issuer together with a stable user ID.
- **Reading a token without validating it.**

## What to say in an interview

1. "The browser carries only a short-lived code. The tokens come through a direct request."
2. "PKCE makes a stolen code useless, and state ties the answer to this browser."
3. "The API checks the issuer, audience, expiry and scope, and then checks the user's access to this item."

Previous: [Authentication](./authentication.md) · Next: [Authorization](./authorization.md)
