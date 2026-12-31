# 02 — Group-based access management

[← 01 — Permission inheritance](../01-permission-inheritance/README.md) · [All fundamentals](../README.md) · Next: [03 — Serverless compute →](../03-serverless-compute/README.md)

> **Remember this:** *People go in groups. Permissions go on groups.*

**What:** you grant permissions to a **group**, such as Data Engineering Group, and add people to that group. Members receive whatever the group has.

**Why:** people change often, but the job a team does changes rarely. Tie access to the job, and people can come and go without anyone touching the folders.

---

## Everyday picture

A hospital has a rule: *"Nurses can enter the medicine room."* It does not keep a list of names on the door. When someone joins as a nurse, they can enter. When they leave the job, they cannot. The rule on the door never changes.

---

## Watch it happen

![Animation: people join and leave the Data Engineering Group while the single folder grant stays the same](./group-lifecycle.svg)

Two people changed. The permission on the folder did not.

---

## Individual vs group

In enterprise environments, granting to groups rather than individual users is the recommended practice.

| Individual-based access | Group-based access |
|---|---|
| Difficult to maintain | Centralised management |
| Repeated permission assignments | Assign permissions once |
| Complex employee offboarding | Remove the employee from the group |
| Difficult to audit at scale | Easier auditing |

**See it in numbers.** A team of 10 people needs access to 5 project folders:

| Approach | Permission grants to maintain |
|---|---|
| Each person on each folder | 10 × 5 = **50** |
| One group on each folder | 1 × 5 = **5** |
| One group on the parent folder | **1** |

The last row is topics 01 and 02 working together:

```mermaid
flowchart LR
    P[Person] -->|is a member of| G[Group]
    G -->|has CAN EDIT on| F[Parent folder]
    F -->|inherited by| C[Child folders<br/>and notebooks]
```

Two different things flow here: **members** receive permissions from their **group**, and **children** receive permissions from their **parent folder**.

---

## Principle of least privilege

> Grant only the permissions required to perform the job. Nothing extra "just in case".

Groups make access *easy*. Least privilege keeps it *safe*. One large group with CAN MANAGE on everything is easy, but wrong.

An example for one project:

| Group | Permission on the project folder | Reason |
|---|---|---|
| Data Engineering Group | CAN EDIT | Builds the pipelines |
| Data Analysts | CAN VIEW | Reads the logic, does not change it |
| Platform Admins | CAN MANAGE | Decides who has access |

**Start low and raise when there is a real need.** People tell you when they have too little access. Nobody tells you when they have too much.

---

## Drill down: the three doors

This is the most common surprise for beginners. **Workspace folder permissions do not automatically grant access to Unity Catalog tables, compute or other separately secured resources.**

![Animation: folder, compute and Unity Catalog table shown as three doors, each opened by its own permission](./three-doors.svg)

| Door | Protects | Example key | Without it |
|---|---|---|---|
| 1. Workspace folder | Notebooks and files | CAN EDIT | You cannot open or edit the notebook |
| 2. Compute | The cluster or SQL warehouse that runs code | CAN ATTACH TO (cluster), CAN USE (SQL warehouse) | You can open the notebook, but not run it there |
| 3. Unity Catalog | The actual data | USE CATALOG + USE SCHEMA + SELECT | The code runs, but the query is refused |

**When access fails, ask: "Which door am I standing at?"** It tells you which permission to request.

---

## In code

<details>
<summary><b>Door 1:</b> grant a group CAN EDIT on the parent folder (Databricks Python SDK)</summary>

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.workspace import (
    WorkspaceObjectAccessControlRequest,
    WorkspaceObjectPermissionLevel,
)

w = WorkspaceClient()
folder = w.workspace.get_status("/Workspace/Shared/Get Intelligence")  # use your own path

w.workspace.update_permissions(
    workspace_object_type="directories",
    workspace_object_id=str(folder.object_id),
    access_control_list=[
        WorkspaceObjectAccessControlRequest(
            group_name="Data Engineering Group",
            permission_level=WorkspaceObjectPermissionLevel.CAN_EDIT,
        )
    ],
)
```

**Be careful:** `update_permissions` changes the entries you send. `set_permissions` **replaces all direct permissions** on the object, so it can remove other people's access by accident.
</details>

<details>
<summary><b>Door 3:</b> let a group read one table (Unity Catalog SQL)</summary>

```sql
GRANT USE CATALOG ON CATALOG sat_bank                          TO `Data Engineering Group`;
GRANT USE SCHEMA  ON SCHEMA  sat_bank.gold                     TO `Data Engineering Group`;
GRANT SELECT      ON TABLE   sat_bank.gold.daily_transactions  TO `Data Engineering Group`;
```

Unity Catalog has inheritance too: a privilege granted on a catalog or schema applies to all current **and future** objects inside it. The same rule as folders: *grant at the top, it flows down.* So `SELECT` on the whole catalog is a big grant. Give it only on purpose.
</details>

---

## Where people get stuck

**"I removed the person from the group, but they still have access."**
Leaving a group removes only what came *from that group*. They may have a direct grant, or belong to another group with access. This is why direct grants to individuals cause trouble later. When somebody leaves the company, their account must also be deactivated, not only removed from groups.

**"Just this once, I will grant it to the person directly."**
These one-time grants are the ones nobody remembers in an audit. If a different level of access is needed, make a group for that job, even if it has one member today.

**"What should I name the group?"**
Name it after the job, not the person: `Data Engineering Group`, not `Ravi's team`.

---

## Try it (10 minutes)

You need a test group, a second user, and permission to manage both.

1. Grant the test group **CAN VIEW** on a demo folder. Do not add the second user yet.
2. Ask the second user to open the folder. **Expect:** no access, if nothing else gives it to them.
3. Add the user to the group. **Expect:** the folder opens. You did not touch the folder.
4. Create a notebook there that reads a table the user has no access to. Raise the group to **CAN RUN** and ask the user to run it. **Expect:** it stops at door 2 or door 3. Say which one, and which permission is missing.
5. Remove the user from the group. **Expect:** the folder access is gone.

Changes can take a short time to appear. Refresh before deciding something is wrong.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Why grant to a group and not to each person?</summary>

You assign once, joiners and leavers are handled by membership, and an audit reads a few groups instead of hundreds of individual grants.
</details>

<details>
<summary>2. A user can open a notebook and run it, but the query says permission denied on the table. Which door, and what is missing?</summary>

Door 3, Unity Catalog. They need USE CATALOG, USE SCHEMA and SELECT, ideally granted to their group.
</details>

<details>
<summary>3. What does least privilege mean in one sentence?</summary>

Give only the access needed to do the job, and nothing more.
</details>

<details>
<summary>4. Interview: "How do you manage access for a data team?"</summary>

"I grant to groups based on job role, not to individuals, and I grant at the parent folder so that everything inside inherits it. I follow least privilege: engineers get edit, analysts get view, and only admins manage permissions. I treat folders, compute and Unity Catalog data as separate layers, because folder access does not give access to tables. When someone joins or leaves, only the group membership changes."
</details>

---

## Both topics in one picture

> **Who?** The group. **Where?** The parent. **How much?** The minimum. **What else?** Check the other doors.

[← 01 — Permission inheritance](../01-permission-inheritance/README.md) · [All fundamentals](../README.md) · Next: [03 — Serverless compute →](../03-serverless-compute/README.md)
