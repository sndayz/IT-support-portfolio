# GLPI knowledge base: structure and review

I rebuilt the knowledge base of my lab's GLPI service desk so that every article follows one template, names roles and groups instead of people, and is checked once a month. All 13 articles were audited and rewritten, and the review process is now a routine, not a one-off clean-up.

## The problem

The articles had grown one at a time, each in its own layout. Some had no escalation section, so a technician had to guess when to stop and pass a ticket on. Some had no verification step, so "fixed" meant "I did the steps", not "the user can work again". Three articles named 8 different people as contacts or approvers. Every time someone joined, left or changed job, those articles silently became wrong. Nobody was responsible for noticing.

## Environment

| Item | Details |
|---|---|
| Ticketing system | GLPI 11 on Ubuntu (`192.168.56.30`), users synced from Active Directory ([AD ↔ GLPI integration](GLPI%20-%20AD%20Integration.md)) |
| Articles | 13, in three categories: *Accounts / Access*, *Devices*, *Service Desk (policy and contacts)* |
| Audience | Tier 1 technicians (published to the whole organisation entity in GLPI) |
| Drafts | Written in Markdown first, then published in GLPI |

## What I built

1. **An article template**, used by every procedure:
   - a header with **Audience**, **Owner** (a role) and **Last reviewed** date
   - **Purpose**: what problem it solves
   - **Scope**: what it covers, and what it does *not* cover
   - **Steps**: what to do, in order
   - **Verification**: a test that proves the user is fixed
   - **Escalation**: when to stop, and which team to pass it to
2. **A lighter version for reference articles** (contacts, priorities, Tier 1 limits): Purpose, Scope, the content, Escalation. They have no steps to follow.
3. **A full audit** of all 13 articles against the template, written up as one draft before anything changed in GLPI.
4. **The rewrite**: template headings added, every personal name replaced by a role or group, all-caps titles changed to sentence case, and one article moved to the right category.
5. **A monthly review routine**: read every published article, list what's missing, out of date or names a person, draft fixes, approve, then publish.

## Decisions

### Roles and groups, never people

An article could say "ask Maria in Finance to approve". I chose to write "a member of *Finance Approvers*" instead. People change jobs and leave, but roles and AD groups stay. Because AD is the single source of truth, a staff change becomes one group change in AD, and the article stays correct with no edit. Where a reader really needs to know *who* holds a role, the article points to the directory, which is kept up to date by the joiner/mover/leaver process.

### One template, with a lighter version for reference articles

I could have forced all five sections onto every article. But a contact list or a priority matrix has no steps to follow, and empty "Steps" headings would only add noise. So procedures get the full template and reference articles get a shorter one. Readers still find Purpose at the top and Escalation at the bottom of every article.

### Verification is a test, not a tick

"Verification" could mean "I followed the steps". I defined it as a check that proves the result. For example, "the user signs in and sets a new password while you are on the call", or "the account is still unlocked after 15 minutes". This stops tickets being closed while the problem is still there.

### Review drafts first, changes after approval

The audit and the monthly review produce a **draft** of every proposed change. Nothing is edited in GLPI until the draft has been read and approved. I used an AI assistant, connected to GLPI with a restricted, no-delete account, to read the articles and draft the fixes, and I approved them before publishing. The KB is what technicians trust, so a wrong article causes wrong fixes on many tickets. One approval step is cheap compared to that. GLPI also keeps every earlier version as a revision, so any change can be rolled back.

## Testing

| Check | Expected | Result |
|---|---|---|
| Every procedure has all five template sections | No missing headings | Passed: 9 procedures |
| Reference articles have Purpose, Scope and Escalation | No missing headings | Passed: 4 reference articles |
| Search all articles for personal names | None left | Passed: 8 names, in 3 articles, replaced by roles and groups |
| Articles visible to a technician account that didn't write them | All 13 visible | Passed, after the fix in Problems and fixes |
| Earlier versions kept | A revision exists for each changed article | Passed |

## Problems and fixes

### Articles were invisible to other accounts

A technician account that hadn't written the articles could search the knowledge base but found nothing.

- **Cause:** in GLPI, a new article has no **target** (who it's published to). Until it has one, it's unpublished and only its writer can see it.
- **Fix:** I published each article to the organisation's entity, so every technician in it can see it. User-facing how-tos would go in the FAQ instead, which is the only part Self-Service users see.

### One article was filed in the wrong category

*Software installation and local admin rights* was under Accounts / Access, but it's about devices.

- **Cause:** it was filed when the article was first written, before the categories were settled.
- **Fix:** moved to *Devices* by hand in the GLPI interface. The bulk rewrite couldn't change categories, so this was a separate manual step on the checklist.

## Next steps / in production

- **Link the KB from ticket solutions**, so every repeat ticket points to the article that solved it, and the article's use can be measured.
- **Add an owner reminder**: each Owner role gets the list of its articles due for review each month.
- **Retire, don't just edit**: an article for a system that's gone should be archived, not left to confuse people.
- **User-facing FAQ articles** for the most common self-service tasks, such as resetting your own password.
- **Import articles from files with a script**, so Markdown drafts can be published to GLPI in one step.

## Skills shown

Knowledge base management · GLPI administration · Technical writing for different audiences · Escalation paths · Identity verification and least privilege · Change control (draft, approve, publish) · AD as the source of truth

---
All names, accounts and addresses belong to a private lab environment.
