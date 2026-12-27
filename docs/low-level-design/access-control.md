---
title: Design Role-Based Access Control
sidebar_label: Role-Based Access Control
sidebar_position: 7
---

Access control answers one question: may this user do this action on this resource? The code is short. The difficulty is that a small mistake exposes data, so the design must fail safely.

**Authentication** proves who you are. **Authorization** decides what you may do. This lesson is only about the second.

## Agree on the scope

**Ask:**

- Do users belong to separate customers (tenants)?
- Can roles include other roles?
- Do we need rules for single items, such as "only the owner can edit"?
- How quickly must removing access take effect?

**Assume for this solution:**

- Users get roles **within a tenant**.
- Roles contain permissions and can include other roles.
- Anything not clearly allowed is denied.
- Removing a role takes effect immediately.
- Every decision is recorded.

## Why roles?

Giving permissions directly to each user does not scale. With 1,000 users and 50 permissions, nobody can say who has access to what. Roles group permissions by job, and users get roles.

| Model | Decides by | Good for |
|---|---|---|
| **Role-based (RBAC)** | The user's roles | Most business systems |
| **Attribute-based (ABAC)** | Properties, such as department, time or location | Detailed policies |
| **Relationship-based (ReBAC)** | Links, such as owner, member or parent folder | Document sharing |

Many real systems use roles first, then add attributes or relationships where needed.

## The design

| Type | Responsibility |
|---|---|
| `Permission` | An action on a kind of resource, such as `alerts:read` |
| `RoleCatalog` | Defines roles, and works out all the permissions in each |
| `AccessControl` | Stores who has which role, and answers questions |
| `IAuditLog` | Records every decision |

## Defining roles

```csharp
public readonly record struct Permission(string Resource, string Action)
{
    public override string ToString() => $"{Resource}:{Action}";
}

public record Role(string Name, IReadOnlySet<Permission> Permissions, IReadOnlyList<string> Includes);

public class RoleCatalog
{
    private readonly Dictionary<string, IReadOnlySet<Permission>> _permissions = [];

    public RoleCatalog(IEnumerable<Role> roles)
    {
        Dictionary<string, Role> byName = roles.ToDictionary(role => role.Name);
        var inProgress = new HashSet<string>();

        foreach (string name in byName.Keys) Resolve(name);

        IReadOnlySet<Permission> Resolve(string name)
        {
            if (_permissions.TryGetValue(name, out var known)) return known;
            if (!byName.TryGetValue(name, out Role? role))
                throw new ArgumentException($"Unknown role: {name}");
            if (!inProgress.Add(name))
                throw new ArgumentException($"Roles include each other in a cycle: {name}");

            var all = new HashSet<Permission>(role.Permissions);
            foreach (string included in role.Includes) all.UnionWith(Resolve(included));

            inProgress.Remove(name);
            return _permissions[name] = all;
        }
    }

    public bool Exists(string role) => _permissions.ContainsKey(role);

    public bool Grants(string role, Permission permission) =>
        _permissions.TryGetValue(role, out var permissions) && permissions.Contains(permission);
}
```

Permissions are worked out **once, at startup**. That gives fast checks, and a wrong role name or a cycle stops the program immediately instead of failing later. Finding the cycle is the same depth-first search as in [Topological Sort](../dsa/graphs/topological-sort.md).

After it is built, the catalog never changes, so threads can share it without a lock.

## Making decisions

```csharp
public record AccessDecision(
    DateTimeOffset At, string User, string Tenant, Permission Permission, bool Allowed);

public interface IAuditLog
{
    void Record(AccessDecision decision);
}

public class AccessControl(RoleCatalog catalog, IAuditLog audit, TimeProvider clock)
{
    private readonly Lock _gate = new();
    private readonly Dictionary<(string User, string Tenant), HashSet<string>> _assigned = [];

    public void Assign(string user, string tenant, string role)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(user);
        ArgumentException.ThrowIfNullOrWhiteSpace(tenant);
        if (!catalog.Exists(role)) throw new ArgumentException($"Unknown role: {role}");

        lock (_gate)
        {
            if (!_assigned.TryGetValue((user, tenant), out var roles))
                _assigned[(user, tenant)] = roles = [];
            roles.Add(role);
        }
    }

    public void Revoke(string user, string tenant, string role)
    {
        lock (_gate)
        {
            if (_assigned.TryGetValue((user, tenant), out var roles) && roles.Remove(role)
                && roles.Count == 0)
                _assigned.Remove((user, tenant));
        }
    }

    public bool IsAllowed(string user, string tenant, Permission permission)
    {
        bool allowed;
        lock (_gate)
        {
            allowed = _assigned.TryGetValue((user, tenant), out var roles)
                && roles.Any(role => catalog.Grants(role, permission));
        }

        audit.Record(new AccessDecision(clock.GetUtcNow(), user, tenant, permission, allowed));
        return allowed;
    }
}
```

### Decisions to explain

- **Default deny.** An unknown user, tenant or permission gives `false`. There is no path that allows access by accident.
- **The tenant is part of the key.** You cannot ask a question without saying which tenant it is about. An administrator in one tenant has no power in another.
- **The audit call is outside the lock**, so a slow log does not block other checks.
- **If the audit log fails, `IsAllowed` throws**, and the action does not go ahead. For sensitive systems, that is usually right. Otherwise, write to a local queue first. Raise this choice with the interviewer.

## The tests

For security code, test what must be **denied** at least as carefully as what is allowed.

```csharp
public class ListAuditLog : IAuditLog
{
    public List<AccessDecision> Decisions { get; } = [];
    public void Record(AccessDecision decision) => Decisions.Add(decision);
}

public class AccessControlTests
{
    private static readonly Permission Read = new("alerts", "read");
    private static readonly Permission Close = new("alerts", "close");
    private static readonly Permission ManageUsers = new("users", "manage");

    private readonly ListAuditLog _audit = new();
    private readonly AccessControl _access;

    public AccessControlTests()
    {
        var catalog = new RoleCatalog(
        [
            new Role("admin", new HashSet<Permission> { ManageUsers }, ["analyst"]),
            new Role("analyst", new HashSet<Permission> { Close }, ["reader"]),
            new Role("reader", new HashSet<Permission> { Read }, [])
        ]);
        _access = new AccessControl(catalog, _audit, TimeProvider.System);
    }

    [Theory]
    [InlineData("reader", true, false, false)]
    [InlineData("analyst", true, true, false)]
    [InlineData("admin", true, true, true)]
    public void Roles_include_the_permissions_of_other_roles(
        string role, bool read, bool close, bool manage)
    {
        _access.Assign("sam", "contoso", role);

        Assert.Equal(read, _access.IsAllowed("sam", "contoso", Read));
        Assert.Equal(close, _access.IsAllowed("sam", "contoso", Close));
        Assert.Equal(manage, _access.IsAllowed("sam", "contoso", ManageUsers));
    }

    [Fact]
    public void A_role_in_one_tenant_gives_nothing_in_another()
    {
        _access.Assign("sam", "contoso", "admin");

        Assert.False(_access.IsAllowed("sam", "fabrikam", Read));
    }

    [Fact]
    public void Anything_unknown_is_denied()
    {
        _access.Assign("sam", "contoso", "admin");

        Assert.False(_access.IsAllowed("nobody", "contoso", Read));
        Assert.False(_access.IsAllowed("sam", "contoso", new Permission("alerts", "delete")));
    }

    [Fact]
    public void Revoking_takes_effect_immediately()
    {
        _access.Assign("sam", "contoso", "reader");
        _access.Revoke("sam", "contoso", "reader");

        Assert.False(_access.IsAllowed("sam", "contoso", Read));
    }

    [Fact]
    public void Denied_requests_are_recorded_too()
    {
        _access.IsAllowed("sam", "contoso", Read);

        AccessDecision decision = Assert.Single(_audit.Decisions);
        Assert.False(decision.Allowed);
        Assert.Equal("contoso", decision.Tenant);
    }

    [Fact]
    public void Invalid_role_definitions_are_rejected_at_startup()
    {
        var none = new HashSet<Permission>();

        Assert.Throws<ArgumentException>(() => new RoleCatalog(
            [new Role("a", none, ["b"]), new Role("b", none, ["a"])]));
        Assert.Throws<ArgumentException>(() => new RoleCatalog(
            [new Role("a", none, ["missing"])]));
    }
}
```

## Follow-up: rules for single items

"Analysts may close alerts, but only the ones assigned to them." Roles alone cannot express this. Keep the role check, then add a rule that looks at the item:

```csharp
public record Alert(string Id, string Tenant, string AssignedTo);

public class AlertPolicy(AccessControl access)
{
    private static readonly Permission Close = new("alerts", "close");

    // The tenant comes from the stored alert, never from the request.
    public bool CanClose(string user, Alert alert) =>
        access.IsAllowed(user, alert.Tenant, Close) && alert.AssignedTo == user;
}

public class AlertPolicyTests
{
    [Fact]
    public void Only_the_assigned_analyst_can_close_an_alert()
    {
        var catalog = new RoleCatalog(
            [new Role("analyst", new HashSet<Permission> { new("alerts", "close") }, [])]);
        var access = new AccessControl(catalog, new ListAuditLog(), TimeProvider.System);
        access.Assign("sam", "contoso", "analyst");
        access.Assign("kim", "contoso", "analyst");
        var policy = new AlertPolicy(access);

        Assert.True(policy.CanClose("sam", new Alert("1", "contoso", "sam")));
        Assert.False(policy.CanClose("kim", new Alert("1", "contoso", "sam")));
        Assert.False(policy.CanClose("sam", new Alert("2", "fabrikam", "sam")));
    }
}
```

Checking only the role and forgetting the item is one of the most common security bugs in web services. A user changes the ID in a URL and sees someone else's data. It is called **broken object level authorization**.

## Other follow-ups

| Question | Answer |
|---|---|
| Can we add "deny" rules? | Yes. Make deny always win over allow, so that the order of rules does not matter |
| Temporary access? | Store an expiry time with the assignment, and check it on every decision |
| Who can give out roles? | Require a permission for it, and never let users grant more than they have |
| Checks are too slow | Cache decisions for a short time. Agree on how long removed access may continue to work |
| Many services need this | Run a central service, or send signed policies to each one so that checks stay local |

### Removing access when roles are in a token

If roles are stored inside a signed token, removing a role has no effect until the token expires. The usual options are short token lifetimes, checking a list of cancelled tokens, or looking up roles on the server for sensitive actions. This trade-off between speed and control is worth discussing in depth.

## Common mistakes

- **Checking role names in code**, such as `if (user.IsAdmin)`. Check a **permission** instead, so that roles can change without changing code.
- **Allowing access when an error happens.** A failure must mean no.
- **Hiding a button and calling it security.** The server must check every request.
- **Leaving the tenant out** of a query, a check or a cache key.
- **Recording only successful access.** Failed attempts are what reveal an attack.

Previous: [Rate Limiter](./rate-limiter.md) · Back to [Low-Level Design](./intro.md)
