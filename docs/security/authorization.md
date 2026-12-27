---
title: Authorization
sidebar_position: 5
---

Authorization answers "may this user do this, to this item?". Broken access control is one of the most common serious problems in web applications, usually because one check is missing.

For roles, tenants and audit logs in code, see [Design Role-Based Access Control](../low-level-design/access-control.md). This lesson covers sharing, and how to apply checks across a system.

## Choosing a model

| Model | The question it asks | Good for | Weakness |
|---|---|---|---|
| **Role-based (RBAC)** | What is the user's job? | Business systems | Too many roles when rules are detailed |
| **Attribute-based (ABAC)** | What is true about the user, item and situation? | Rules on department, location, device | Hard to answer "who can see this?" |
| **Relationship-based (ReBAC)** | How is the user connected to the item? | Sharing, folders, teams | Must follow links between items |

They work well together. A document service may use relationships for sharing, roles for administrators, and an attribute rule such as "only from managed devices".

## Two parts of the system

- **The decision point** answers yes or no. Keep the rules in one place.
- **The enforcement point** asks the question and blocks the request. It must exist on **every** path to the data.

The path that gets forgotten is often not the main API. Check exports, search results, background jobs, file links, caches and old API versions.

## Worked problem: document sharing

**Question:** design permissions for a service where people share documents and folders with users and groups.

**Rules:**

- Levels are none, view, edit and owner. Each includes the ones before it.
- Access to a folder gives the same access to everything inside it.
- Access can be given to a user or to a group.
- If several rules apply, the highest level wins.

```csharp
public enum AccessLevel { None, View, Edit, Owner }

public class DocumentAccess
{
    private readonly Dictionary<(string Subject, string Item), AccessLevel> _grants = [];
    private readonly Dictionary<string, string> _parent = [];          // item -> folder
    private readonly Dictionary<string, HashSet<string>> _groups = []; // user -> groups

    public void AddToGroup(string user, string group)
    {
        if (!_groups.TryGetValue(user, out var groups)) _groups[user] = groups = [];
        groups.Add(group);
    }

    public void RemoveFromGroup(string user, string group) =>
        _groups.GetValueOrDefault(user)?.Remove(group);

    /// <summary>For setting up new items. A real move needs Edit on the item and both folders.</summary>
    public void Place(string item, string folder)
    {
        for (string? current = folder; current != null; current = _parent.GetValueOrDefault(current))
            if (current == item) throw new ArgumentException("A folder cannot contain itself.");
        _parent[item] = folder;
    }

    /// <summary>Used by the system when an item is created.</summary>
    public void SetOwner(string user, string item) => _grants[(user, item)] = AccessLevel.Owner;

    public void Share(string actor, string subject, string item, AccessLevel level)
    {
        if (LevelFor(actor, item) < AccessLevel.Owner)
            throw new UnauthorizedAccessException("Only an owner can change sharing.");

        if (level == AccessLevel.None) _grants.Remove((subject, item));
        else _grants[(subject, item)] = level;
    }

    public AccessLevel LevelFor(string user, string item)
    {
        List<string> subjects = [user, .. _groups.GetValueOrDefault(user) ?? []];
        var best = AccessLevel.None;

        // Look at the item, then its folder, then that folder's folder, and so on.
        for (string? current = item; current != null; current = _parent.GetValueOrDefault(current))
            foreach (string subject in subjects)
                if (_grants.TryGetValue((subject, current), out AccessLevel level) && level > best)
                    best = level;

        return best;
    }
}
```

```csharp
public class DocumentAccessTests
{
    private readonly DocumentAccess _access = new();

    public DocumentAccessTests()
    {
        _access.SetOwner("user:sam", "folder:team");
        _access.Place("folder:plans", "folder:team");
        _access.Place("doc:budget", "folder:plans");
    }

    [Fact]
    public void Access_is_inherited_from_folders()
    {
        _access.Share("user:sam", "user:kim", "folder:team", AccessLevel.View);

        Assert.Equal(AccessLevel.View, _access.LevelFor("user:kim", "doc:budget"));
        Assert.Equal(AccessLevel.None, _access.LevelFor("user:lee", "doc:budget"));
    }

    [Fact]
    public void Access_to_a_document_does_not_open_its_folder()
    {
        _access.Share("user:sam", "user:kim", "doc:budget", AccessLevel.Edit);

        Assert.Equal(AccessLevel.Edit, _access.LevelFor("user:kim", "doc:budget"));
        Assert.Equal(AccessLevel.None, _access.LevelFor("user:kim", "folder:plans"));
    }

    [Fact]
    public void Leaving_a_group_removes_its_access()
    {
        _access.AddToGroup("user:kim", "group:finance");
        _access.Share("user:sam", "group:finance", "folder:plans", AccessLevel.Edit);
        Assert.Equal(AccessLevel.Edit, _access.LevelFor("user:kim", "doc:budget"));

        _access.RemoveFromGroup("user:kim", "group:finance");
        Assert.Equal(AccessLevel.None, _access.LevelFor("user:kim", "doc:budget"));
    }

    [Fact]
    public void An_editor_cannot_share()
    {
        _access.Share("user:sam", "user:kim", "doc:budget", AccessLevel.Edit);

        Assert.Throws<UnauthorizedAccessException>(() =>
            _access.Share("user:kim", "user:kim", "doc:budget", AccessLevel.Owner));
    }

    [Fact]
    public void A_folder_cannot_be_placed_inside_itself() =>
        Assert.Throws<ArgumentException>(() => _access.Place("folder:team", "folder:plans"));
}
```

**Cost:** a check is O(d × g), where d is the folder depth and g is the number of groups. This example is for one thread and keeps its data in memory.

### Making it work at scale

| Problem | Approach |
|---|---|
| Deep folders and nested groups make checks slow | Cache results briefly, or store the expanded access in advance |
| Listing "all documents I can see" | Do not check millions of items one by one. Keep an index for each user or group |
| Removed access still works for a while | Agree on a maximum delay. Skip the cache for sensitive actions |
| Search shows titles the user cannot open | Filter by permission **inside** the search query |

**The order of changes matters.** Suppose you remove Kim from a folder and then add a secret document to it. If the servers see the document first and the removal later, Kim can read it. Google's Zanzibar system deals with this by letting a check ask for data at least as new as a given change.

## Applying checks in an API

Put the rule inside the query, so that a forgotten check returns nothing:

```sql
SELECT id, title FROM alerts
WHERE id = @id AND tenant_id = @tenantFromSession;
```

- **Take the user and tenant from the verified session**, never from the request.
- **Return 404 rather than 403** when even the existence of the item is private.
- **Random IDs help, but are not a permission check.** Links get shared and logged.
- **Require authorization by default** for all endpoints, and mark the few public ones. In ASP.NET Core, use a fallback policy.

### Too much data, in or out

Checking the item is not always enough. Also check the **fields**:

- **Out:** do not return the whole database object. An internal note may go along with it.
- **In:** do not copy the whole request into your object. A user may add `"isAdmin": true`. Use a request type that contains only the allowed fields.

## Testing authorization

Write a table of every role and action with the expected answer, and run it as tests. Always include:

1. No sign-in
2. Signed in, but with no rights
3. The right role in the **wrong tenant**
4. The right role, but **another user's item**

Cases 3 and 4 find the most serious bugs.

## Common mistakes

- **Checking only that the user is signed in.**
- **Checking only in the user interface.**
- **Checking the list page but not the detail, export or download.**
- **Trusting a role or tenant sent by the client.**
- **The confused deputy:** a powerful service does something for a user without checking that **user's** rights. Pass the user's identity along, and check it.

## What to say in an interview

1. "Sharing is about relationships, so I would model links between users, groups, folders and documents."
2. "The tenant is part of every query, so a missed check returns nothing."
3. "Cached permissions mean a delay when access is removed. I would accept a minute for viewing, and none for sharing."

Previous: [OAuth 2.0 and OpenID Connect](./oauth-openid-connect.md) · Next: [Applied Cryptography](./cryptography.md)
