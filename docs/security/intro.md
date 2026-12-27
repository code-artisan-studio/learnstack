---
title: Security Engineering
sidebar_label: Security Engineering
sidebar_position: 1
---

Security for software engineers: how to design, build and run services that protect users and data. These topics come up in system design rounds, code reviews and day-to-day work, even when the job is not a security role.

## Core topics

| Topic                            | What you will learn                                                          | Interview question                                       |
| -------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------- |
| **[Security principles](./threat-modeling.md)** | Least privilege, defense in depth, default deny and Zero Trust               | How would you limit the damage from a stolen credential? |
| **[Threat modeling](./threat-modeling.md)** | Trust boundaries, data flow diagrams and STRIDE                              | Find the main threats in a file upload service           |
| **[Authentication](./authentication.md)** | Sessions, tokens, multi-factor authentication and passkeys                   | Compare session cookies with JSON Web Tokens             |
| **[OAuth 2.0 and OpenID Connect](./oauth-openid-connect.md)** | Authorization code flow with PKCE, scopes, and access, refresh and ID tokens | What happens when a user signs in with another provider? |
| **[Authorization](./authorization.md)** | Role, attribute and relationship-based access control                        | Design permissions for a document sharing service        |
| **[Service identity](./secrets-and-identity.md)** | Managed identities, workload identity and mutual TLS                         | How does one service prove who it is to another?         |
| **[Applied cryptography](./cryptography.md)** | Hashing, encryption, signatures and TLS, and which one to use                | Why are passwords hashed and not encrypted?              |
| **[Secrets and key management](./secrets-and-identity.md)** | Vaults, rotation and envelope encryption                                     | Rotate a database password with no downtime              |
| **[Secure coding](./secure-coding.md)** | Injection, cross-site scripting, request forgery and unsafe deserialization  | Review this endpoint for vulnerabilities                 |

## Advanced topics

| Topic                      | What you will learn                                          | Interview question                                         |
| -------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| **Multi-tenant isolation** | Separating data, compute and keys between customers          | How do you prove one tenant cannot read another's data?    |
| **[Audit and detection](../system-design/Design%20Problems/Security%20Log%20Pipeline.md)** | Tamper-resistant logs, alerts and reducing false alarms      | Design a pipeline that detects suspicious sign-ins         |
| **Supply chain security**  | Dependencies, signed builds and pipeline permissions         | How would you respond to a compromised package?            |
| **Incident response**      | Containing, investigating, recovering and learning           | Walk through your first hour after a key leaks             |
| **[AI and agent security](./ai-agent-security.md)** | Prompt injection, output validation and limiting tool access | How would you secure an agent that can call internal APIs? |
| **Privacy and compliance** | Data classification, retention and deletion                  | How do you delete one user's data everywhere?              |

## Related notes

- [Microsoft Entra ID](../Cloud/azure/active-directory/index.md)
- [Session management](../system-design/Traffic%20and%20Sessions/Session%20Management.md)
- [Throttling](../system-design/Reliability%20and%20Operations/Throttling.md)
- [AI security and governance](../Artificial%20Intelligence/Security%20and%20Governance/overview.md)

## You are ready when you can

- Draw the trust boundaries for a system and name the main threats at each one
- Explain the authorization code flow with PKCE without notes
- Choose between hashing, encryption and signing for a given need
- Add security to a system design without being asked
