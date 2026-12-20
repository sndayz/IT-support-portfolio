# GLPI

GLPI 11 is the ticketing system in my home lab. It runs on Ubuntu, reads its users from Active Directory, and holds the service desk's knowledge base.

| Write-up | What it covers |
|---|---|
| [GLPI ↔ Active Directory integration](GLPI%20-%20AD%20Integration.md) | LDAP connection, a read-only service account, hourly sync, leavers and restores, rights from AD groups |
| [Knowledge base: structure and review](KB%20Structure.md) | One article template, roles and groups instead of names, a monthly review with approval before publishing |

Read the AD integration first. The knowledge base builds on it, because articles name AD groups and roles rather than people.
