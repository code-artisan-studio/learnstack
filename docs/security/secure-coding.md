---
title: Secure Coding
sidebar_position: 8
---

Most coding vulnerabilities have one cause: **data from outside is treated as an instruction**. The database, the browser, the file system or the network then does what the attacker wrote.

## The rule

1. **Validate input** when it arrives. Accept what you expect, instead of trying to block what is bad.
2. **Keep data separate from commands**, with parameters and safe APIs.
3. **Encode output** for the place where it is used.

Validation alone is not enough. `O'Brien` is a valid name, and it can still break a query built from text.

## Injection

```csharp
// Wrong: the name becomes part of the command.
command.CommandText = $"SELECT id FROM users WHERE name = '{name}'";
```

With the name `' OR 1=1 --`, the query returns every user. A **parameter** is always treated as a value:

```csharp
public class UserSearch(SqliteConnection connection)
{
    private static readonly Dictionary<string, string> SortColumns = new()
    {
        ["name"] = "name",
        ["newest"] = "id DESC"
    };

    public List<string> Find(string name, string sort = "name")
    {
        // A column name cannot be a parameter, so choose from a fixed list.
        if (!SortColumns.TryGetValue(sort, out string? orderBy))
            throw new ArgumentException("Unknown sort order.");

        using SqliteCommand command = connection.CreateCommand();
        command.CommandText = $"SELECT name FROM users WHERE name = $name ORDER BY {orderBy}";
        command.Parameters.AddWithValue("$name", name);

        var names = new List<string>();
        using SqliteDataReader reader = command.ExecuteReader();
        while (reader.Read()) names.Add(reader.GetString(0));
        return names;
    }
}
```

The same idea applies to operating system commands. Pass arguments as a list, and never build one string for a shell.

As a second layer, give the application's database login only the rights it needs.

## Cross-site scripting (XSS)

A user saves a comment containing a script. When others view the page, it runs **as them**.

| Defense | Notes |
|---|---|
| **Encode output** | React and Razor do this by default. Avoid `dangerouslySetInnerHTML` and `Html.Raw` |
| **Clean HTML** with a trusted library | Only when users must be able to write HTML |
| **Content Security Policy** | A second layer that limits which scripts can run |
| `HttpOnly` cookies | The script cannot read the session cookie, although it can still act as the user |

Encoding depends on the place. HTML text, a URL and a script each need different rules. A link such as `javascript:...` is dangerous even when it is encoded for HTML, so also check that links use `http` or `https`.

## Cross-site request forgery (CSRF)

The user is signed in to your site and visits a harmful page. That page sends a request to your site, and the browser **adds the user's cookie automatically**.

- Set `SameSite` on cookies.
- Use anti-forgery tokens for forms.
- Never change data in a `GET` request.

An API that takes a token in the `Authorization` header does not have this problem, because browsers do not add that header by themselves.

**XSS and CSRF are different.** In XSS, the attacker's code runs inside your page. In CSRF, another site uses the user's cookie without seeing the answer.

## Path traversal

A download endpoint takes a file name. The attacker sends `../../etc/passwd`.

```csharp
public static class SafePath
{
    public static string Resolve(string rootFolder, string fileName)
    {
        string root = Path.TrimEndingDirectorySeparator(Path.GetFullPath(rootFolder))
            + Path.DirectorySeparatorChar;
        string full = Path.GetFullPath(Path.Combine(root, fileName));

        // Compare the final path, after all ".." parts are worked out.
        if (!full.StartsWith(root, StringComparison.Ordinal))
            throw new UnauthorizedAccessException("The file is outside the allowed folder.");
        return full;
    }
}
```

The separator at the end of the root matters. Without it, `/data/files-secret` would seem to be inside `/data/files`.

This check does not follow symbolic links, so do not let users create them there. **A better design is to avoid the problem:** give each file a random ID, and look up its location in the database.

## Server-side request forgery

Your service downloads a URL given by the user, for example to show a link preview. The attacker sends an internal address. This is **SSRF**. In a cloud, the target is often `169.254.169.254`, which can return the service's own access token.

Checking the text of the URL is not enough:

- A normal-looking name can point to an internal address.
- The name can point to a safe address when you check, and to an internal one when you connect.
- A safe site can redirect to an internal one.

**Check the actual IP address at the moment of connecting:**

```csharp
public static class SafeHttp
{
    public static HttpClient CreateClient() => new(new SocketsHttpHandler
    {
        UseProxy = false,
        ConnectCallback = async (context, stop) =>
        {
            // Runs for every new connection, including after a redirect.
            IPAddress[] addresses = await Dns.GetHostAddressesAsync(context.DnsEndPoint.Host, stop);
            if (addresses.Length == 0 || !addresses.All(IsPublic))
                throw new HttpRequestException("The address is not allowed.");

            var socket = new Socket(SocketType.Stream, ProtocolType.Tcp) { NoDelay = true };
            try
            {
                // Connect to the addresses we checked, without a second name lookup.
                await socket.ConnectAsync(addresses, context.DnsEndPoint.Port, stop);
                return new NetworkStream(socket, ownsSocket: true);
            }
            catch
            {
                socket.Dispose();
                throw;
            }
        }
    })
    {
        Timeout = TimeSpan.FromSeconds(10),
        MaxResponseContentBufferSize = 1_000_000
    };

    public static bool IsPublic(IPAddress address)
    {
        if (address.IsIPv4MappedToIPv6) address = address.MapToIPv4();
        byte[] b = address.GetAddressBytes();

        if (b.Length == 16)
            return (b[0] & 0xE0) == 0x20                    // normal public range, 2000::/3
                && !(b[0] == 0x20 && b[1] == 0x02)          // 6to4 can hide an IPv4 address
                && !address.IsIPv6Teredo;

        return !(b[0] is 0 or 10 or 127 or >= 224           // local, private, multicast, reserved
            || (b[0] == 100 && b[1] is >= 64 and <= 127)    // shared by network providers
            || (b[0] == 169 && b[1] == 254)                 // link-local, cloud metadata
            || (b[0] == 172 && b[1] is >= 16 and <= 31)
            || (b[0] == 192 && b[1] == 168)
            || (b[0] == 192 && b[1] == 0 && b[2] == 0)
            || (b[0] == 198 && b[1] is 18 or 19));
    }
}
```

Add a second layer in the network: run this feature in a place that **cannot reach** internal services. If you know which sites are needed, allow only those.

## Open redirects

After sign-in, the site sends the user to `?returnUrl=...`. An attacker puts a fake site there. Accept only local paths:

```csharp
public static class SafeRedirect
{
    public static bool IsLocal(string? url) =>
        url is ['/', ..]
        && url is not ['/', '/' or '\\', ..]   // "//evil.com" leads to another site
        && !url.Any(char.IsControl);
}
```

ASP.NET Core has `Url.IsLocalUrl` and `LocalRedirect` for this.

## Unsafe deserialization

Some formats can create **any type** named in the data, and that can run code. Never use `BinaryFormatter`, or JSON settings that read type names from untrusted input. Read into a fixed type with `System.Text.Json`, and limit the size and depth.

## The tests

```csharp
public class SecureCodingTests
{
    [Fact]
    public void Search_treats_an_attack_as_a_plain_name()
    {
        using var connection = new SqliteConnection("Data Source=:memory:");
        connection.Open();
        using SqliteCommand setup = connection.CreateCommand();
        setup.CommandText = """
            CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT);
            INSERT INTO users (name) VALUES ('Sam'), ('O''Brien');
            """;
        setup.ExecuteNonQuery();
        var search = new UserSearch(connection);

        Assert.Equal(["O'Brien"], search.Find("O'Brien"));
        Assert.Empty(search.Find("' OR 1=1 --"));
        Assert.Throws<ArgumentException>(() => search.Find("Sam", "id; DROP TABLE users"));
    }

    [Theory]
    [InlineData("../secret.txt")]
    [InlineData("a/../../secret.txt")]
    [InlineData("../files-secret/a.txt")]
    [InlineData("/etc/passwd")]
    public void Path_cannot_leave_the_folder(string name) =>
        Assert.Throws<UnauthorizedAccessException>(() => SafePath.Resolve("/data/files", name));

    [Fact]
    public void Path_inside_the_folder_is_allowed() => Assert.EndsWith(
        Path.Combine("files", "a", "b.txt"), SafePath.Resolve("/data/files", "a/b.txt"));

    [Theory]
    [InlineData("8.8.8.8", true)]
    [InlineData("2606:4700:4700::1111", true)]
    [InlineData("127.0.0.1", false)]
    [InlineData("10.1.2.3", false)]
    [InlineData("172.16.0.1", false)]
    [InlineData("172.32.0.1", true)]
    [InlineData("192.168.1.1", false)]
    [InlineData("198.18.0.1", false)]
    [InlineData("8.19.0.1", true)]
    [InlineData("169.254.169.254", false)]
    [InlineData("0.0.0.0", false)]
    [InlineData("::1", false)]
    [InlineData("::ffff:8.8.8.8", true)]
    [InlineData("::ffff:169.254.169.254", false)]
    [InlineData("fd00::1", false)]
    [InlineData("fe80::1", false)]
    [InlineData("2002:7f00:1::", false)]
    public void Only_public_addresses_are_allowed(string address, bool expected) =>
        Assert.Equal(expected, SafeHttp.IsPublic(IPAddress.Parse(address)));

    [Theory]
    [InlineData("127.0.0.1")]
    [InlineData("localhost")]
    [InlineData("2130706433")] // 127.0.0.1 written as one number
    public async Task Client_refuses_internal_hosts(string host)
    {
        // A real server is listening, so only our check can stop the request.
        using var server = new TcpListener(IPAddress.Loopback, 0);
        server.Start();
        int port = ((IPEndPoint)server.LocalEndpoint).Port;
        using HttpClient client = SafeHttp.CreateClient();

        await Assert.ThrowsAsync<HttpRequestException>(() => client.GetAsync($"http://{host}:{port}/"));
        Assert.False(server.Pending());
    }

    [Theory]
    [InlineData("/home?tab=1", true)]
    [InlineData("https://evil.com", false)]
    [InlineData("//evil.com", false)]
    [InlineData("/\\evil.com", false)]
    [InlineData("/\t/evil.com", false)]
    [InlineData("", false)]
    [InlineData(null, false)]
    public void Redirects_stay_on_this_site(string? url, bool expected) =>
        Assert.Equal(expected, SafeRedirect.IsLocal(url));
}
```

## Reviewing an endpoint

When asked to review code for security, go through the same questions in order:

1. **Who can call it?** Is sign-in required?
2. **May this user touch this item?** Is the tenant checked?
3. **Where does each input go?** Follow it to queries, files, commands, URLs and pages.
4. **How much can be sent?** Look for size limits, page limits and [rate limits](../low-level-design/rate-limiter.md).
5. **What comes back?** Look for extra fields and detailed errors.
6. **What is logged?** Look for missing events, and for secrets that should not be there.
7. **What if two requests arrive together?** Look for a [check and then a separate action](../low-level-design/concurrency.md).

Start with 1 and 2. They are the most serious, and missing checks are harder to see than bad code.

## Beyond your own code

- **Dependencies:** scan for known problems, update often, and lock versions.
- **Static analysis** in the pipeline finds many injection bugs before review.
- **Errors:** show the user a simple message with an ID, and keep the details in the log.

## Common mistakes

- **Blocking bad words** such as `SELECT` or `../`. Attackers find another way to write them.
- **Trusting data because it came from your database.**
- **Checking in the browser only.**
- **Checking one thing and using another**, as with a name looked up twice.

## What to say in an interview

1. "I will follow each input to where it is used."
2. "Parameters fix this, because the database never reads the value as a command."
3. "I would check the address at connection time, and also block internal access at the network level."

Previous: [Secrets and Service Identity](./secrets-and-identity.md) · Next: [AI and Agent Security](./ai-agent-security.md)
