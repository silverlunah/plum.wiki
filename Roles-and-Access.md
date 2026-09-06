# Roles and Access

Plum has two levels of permission: an **account role** (`User.role`) and a **per-project membership**.

## Account roles

| Role | Reach |
| --- | --- |
| **owner** | Every project and every setting, account-wide. Manages users, runners, backup, and creates projects. There is exactly one owner (the first account created). |
| **admin** | Full settings, but only for the projects they are assigned to. Cannot create projects, manage users, runners or backup — but can reset a `user`'s password (see below). |
| **user** | The projects they are assigned to. No settings access. |

The owner is an **implicit member of every project** — it never needs to be added to one.

## What each role sees

- **Automated Tests, Reports, Scheduled, Test Repository, run bar** — any member of the project.
- **Settings → Project / Integrations / Test Cases / Activity Logs** — owner, or an admin assigned to that project.
- **Settings → Runners / Backup, and creating or deleting projects** — owner only. An admin's reach stops at its assigned projects.
- **Settings → Users** — the owner gets the full page (add, remove, change roles, the Organization card). An admin gets a cut-down version: the list of `user`s with a **Reset password** action, nothing else.
- **Recording a manual result, claiming a case in a test run** — any member.

## Per-project membership

Add people from **Settings → Users** (owner). For each person you set:

- an account role (`admin` or `user`), and
- which projects they belong to.

A `user` or `admin` with no project assignments sees an empty Plum. The project picker only lists projects the current account can reach.

## Password resets

**Settings → Users** has a **Reset password** action on each row it shows:

- An **owner** can reset an **admin** or a **user**.
- An **admin** can reset a **user**.
- Nobody resets an owner this way — an owner changes their own password under **Settings → Account**.

The reset generates a **random temporary password shown once**. Copy it and hand it over; the person changes it under Settings → Account after signing in. The old password stops working immediately.

## Organization identity and auto-logout

**Settings → Users → Organization** (owner only):

- **Organization name** and **Logo URL** — shown on the login screen. With no logo set, the login screen falls back to the plain Plum wordmark.
- **Auto-logout after** — `6`, `12`, `18` or `24` hours. A session older than this is ended and the person is returned to the login screen. The limit is fixed into each session when the person signs in, so a change only affects logins made **after** it is saved.

## Result history survives removal

Manual test results and activity entries store the person's **name as it was at the time**. Removing someone from a project — or deleting the account — leaves their past results and audit trail intact.

## API keys

- **`PLUM_MCP_KEY`** (an environment variable on the server, for CI) authenticates as the **owner**, instance-wide.
- A **per-member MCP key** minted in Settings → API & MCP authenticates as that member, with that member's role, pinned to the project it was created in. See [[MCP Integration|MCP-Integration]].
- The **registration secret** (`PLUM_NODE_SECRET`) is not a user; it only authorises a node to register and be controlled. See [[Setting Up Nodes|Setting-Up-Nodes]].

Anything created or run through a key is attributed `<name> (MCP)` in the [[Activity Logs|Activity-Logs]] and on the rows it touches.
