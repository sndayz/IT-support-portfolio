# GLPI ↔ Active Directory integration

I connected the GLPI 11 ticketing system to Active Directory over LDAP in my home lab. Users sign in to GLPI with their Windows password, and an hourly sync keeps GLPI accounts, teams and rights in step with AD. New starters appear automatically, and leavers lose access without anyone editing GLPI.

## The problem

Without this, every user exists twice, once in AD and once in GLPI. The service desk has to create each starter in both places, and when someone leaves, their GLPI account is easy to forget. That leaver can still appear in assignment and approver lists, or keep rights they should have lost. Making AD the only place where accounts change removes the double work and the forgotten leaver.

## Environment

| Machine | Role | Address |
|---|---|---|
| DC01 (Windows Server 2022) | Domain controller for `lab.local`: AD, DNS, DHCP | `192.168.56.10` (static) |
| Ubuntu Server | GLPI 11 (web server, PHP with `php-ldap`) | `192.168.56.30` (static) |
| Windows 11 Enterprise | Domain-joined client | DHCP from DC01 |

- All VMs run in VirtualBox on a host-only network (`192.168.56.0/24`), with a NAT adapter for internet access.
- GLPI talks to DC01 over LDAP on port 389.

## What I built

1. **Service account** `svc_glpi` in AD for GLPI's LDAP connection.
2. **LDAP directory** in GLPI: server `dc01.lab.local`, base DN `DC=lab,DC=local`, login field `sAMAccountName`, sync field `objectGUID`.
3. **Connection filter** so GLPI only sees enabled people: no computers, disabled accounts, `svc_*` accounts or the built-in Administrator.
4. **Attribute mapping**: name, email, phone, department and title copied from AD.
5. **Authorisation rules**: AD group → GLPI profile (Technician, Approver, Self-Service).
6. **Team groups** (Service Desk, Identity, Endpoint) imported from AD group membership.
7. **Leaver handling**: users missing from AD are disabled in GLPI, and their dynamic groups and rights are removed.
8. **Scheduled sync**: an hourly cron job on Ubuntu runs GLPI's `ldap:sync` command as the web server user.
9. **Clean-up**: local GLPI users that don't exist in AD removed (kept: the `glpi` admin and one documented API account).

## Decisions

### Base DN at the domain root, scoped with a filter

The base DN is where GLPI starts searching AD. I could have set it to the Staff OU, which only holds user accounts, but GLPI searches for groups under the same base DN, and the security groups it needs are outside Staff. Group import and the authorisation rules would have found nothing. So I kept the base DN at the domain root and used an LDAP filter to decide who GLPI may see: enabled people only, with no `svc_*` service accounts and no built-in Administrator. A filter is safer than importing users carefully by hand, because the hourly sync and first-time logins accept anyone the filter lets through.

### Leavers disabled in GLPI, never deleted

When a user is disabled in AD, the next sync sets their GLPI account to inactive and removes the groups and rights that came from AD. The alternative was deleting the account. I chose not to, because a deleted account loses its link to past tickets: you could no longer see who reported, approved or worked them. Disabling keeps that history for audits and for spotting recurring problems, while the leaver can no longer sign in or be assigned work.

### A dedicated read-only account for the LDAP connection

GLPI needs an AD account to search the directory. An admin account would give it far more access than it needs, and a staff member's account would break the integration when they change their password or leave. I created `svc_glpi` instead: no extra rights (any domain user can already read the directory), blocked from interactive logon, and with a password that never expires so GLPI logins don't stop overnight. Trade-off: nothing forces a password change, so it has to be rotated by hand.

### Profiles from rules, teams from AD groups

GLPI rights come from authorisation rules that read AD group membership: `GG_GLPI_Technicians` gives the Technician profile, `GG_GLPI_Approvers` gives Approver, and everyone else gets Self-Service. Team queues (Service Desk, Identity, Endpoint) come straight from the user's AD groups during the sync. I could have set profiles and teams by hand in GLPI, but then GLPI would drift away from AD. This way a promotion or a team move is one group change in AD, and GLPI follows at the next sync. Self-Service is not a default profile: it comes from a catch-all rule that excludes both GLPI groups, so technicians don't end up with two profiles.

## Testing

| Test | Expected | Result |
|---|---|---|
| Sign in to GLPI as an AD user | Login with the AD password, correct profile from the rules | Passed |
| New starter created in AD | Appears in GLPI after the sync, with groups and profile | Passed |
| Leaver disabled in AD, then full sync | GLPI account inactive, no groups, no rights | Passed |
| Leaver re-enabled in AD | Account active again, groups and rights restored | Passed, but needed **two** syncs (see Problems and fixes) |

## Problems and fixes

### A returning user got their account back, but not their rights

A leaver was re-enabled in AD. After the next sync their GLPI account was active again, but they had no groups and no profile, so they couldn't work their queues. A second sync restored everything.

- **Cause:** the sync handles a restore in two steps. The first run re-enables the account, and the next run rebuilds the groups and rights from AD.
- **Fix:** none needed, because it's how GLPI works. I documented it: with an hourly sync, a returning user can wait up to about two hours. If it's urgent, run the sync by hand twice.

### "Force synchronization" failed for a disabled user

Syncing one leaver from their GLPI user page returned "Error on executing the action".

- **Cause:** that action asks AD for this one user, and the connection filter hides disabled accounts, so AD returns nothing.
- **Fix:** expected behaviour. Leavers are only handled by the **full** sync, which compares AD's list with GLPI's and notices who has gone.

## Next steps / in production

- **Encrypt the connection.** The lab uses plain LDAP on port 389, so the bind password crosses the network in clear text. In production I'd use LDAPS (port 636) with a certificate on the domain controller that the GLPI server trusts.
- **Manage the service account password.** Store it in a password manager and rotate it on a schedule, since AD never forces a change.
- **Choose the sync interval by how fast leavers must lose access**, and agree it with the security team. A shorter interval means more load on the domain controllers.
- **Monitor the sync.** The cron job runs quietly. Log its output and alert on failures, so a broken sync doesn't go unnoticed.
- **Add a second domain controller** as a backup LDAP server in GLPI, so logins keep working if one DC is down.
- **Remove the old, disabled authorisation rule** once the new rules have run for a while.

## Skills shown

Active Directory (users, groups, service accounts) · LDAP (bind, base DN, filters) · GLPI administration · Linux (cron, file permissions, command line) · Joiners, movers and leavers · Least privilege · Testing and documentation

---
All names, accounts and addresses belong to a private lab environment.
