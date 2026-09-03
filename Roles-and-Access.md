# Roles and Access

Plum has two levels of permission: an **account role** (`User.role`) and a **per-project membership**.

## Account roles

| Role | Reach |
| --- | --- |
| **owner** | Every project and every setting, account-wide. Manages users, runners, backup, and creates projects. There is exactly one owner (the first account created). |
| **admin** | Full settings, but only for the projects they are assigned to. Cannot create projects, manage users, runners or backup. |
| **user** | The projects they are assigned to. No settings access. |

The owner is an **implicit member of every project** — it never needs to be added to one.

## What each role sees

- **Automated Tests, Reports, Scheduled, Test Repository, run bar** — any member of the project.
- **Settings → Project / Integrations / Test Cases / Activity Logs** — owner, or an admin assigned to that project.
- **Settings → Users / Runners / Backup, and creating or deleting projects** — owner only. An admin's reach stops at its assigned projects.
- **Recording a manual result, claiming a case in a test run** — any member.

## Per-project membership

Add people from **Settings → Users** (owner). For each person you set:

- an account role (`admin` or `user`), and
- which projects they belong to.

A `user` or `admin` with no project assignments sees an empty Plum. The project picker only lists projects the current account can reach.

## Result history survives removal

Manual test results and activity entries store the person's **name as it was at the time**. Removing someone from a project — or deleting the account — leaves their past results and audit trail intact.

## API keys

- **`PLUM_MCP_KEY`** (an environment variable on the server, for CI) authenticates as the **owner**, instance-wide.
- A **per-member MCP key** minted in Settings → API & MCP authenticates as that member, with that member's role, pinned to the project it was created in. See [[MCP Integration|MCP-Integration]].
- The **registration secret** (`PLUM_NODE_SECRET`) is not a user; it only authorises a node to register and be controlled. See [[Setting Up Nodes|Setting-Up-Nodes]].

Anything created or run through a key is attributed `<name> (MCP)` in the [[Activity Logs|Activity-Logs]] and on the rows it touches.
