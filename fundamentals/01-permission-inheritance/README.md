# 01 — Permission inheritance

[← All fundamentals](../README.md) · Next: [02 — Group-based access management →](../02-group-based-access/README.md)

> **Remember this:** *Grant at the top, it flows down.*

**What:** when you grant a permission on a parent folder, its child folders and notebooks receive it automatically. The correct term is **inherited permissions**.

**Why:** without it, you would repeat the same grant on every folder and every new notebook, and sooner or later forget one.

---

## Everyday picture

An office building gives you a key card for the **3rd floor**. It opens every room on that floor. Nobody programs your card room by room, and when a new room is built on that floor, your card opens that one too.

| Building | Databricks workspace |
|---|---|
| Floor | Parent folder |
| Room | Child folder |
| Desk in the room | Notebook |
| Key card for the floor | Permission on the parent folder |

---

## Watch it happen

The **Data Engineering Group** gets **CAN EDIT** on the parent folder **Get Intelligence**. Watch it reach all five children.

![Animation: one CAN EDIT grant on the parent folder flows to five child folders](./inheritance-flow.svg)

The same thing as text:

```text
Get Intelligence                  Data Engineering Group: CAN EDIT   (direct)
├── 01_Data_Generation            CAN EDIT — Inherited
├── 02_Data_Storage               CAN EDIT — Inherited
├── 03_Data_Ingestion             CAN EDIT — Inherited
├── 04_Data_Transformation        CAN EDIT — Inherited
└── 05_Data_Serving               CAN EDIT — Inherited
```

There is no need to assign the same permission to every child folder.

---

## Drill down: one permission, level by level

Now zoom in to a single folder. Parent → child → notebook.

![Animation: drill-down from parent folder to child folder to notebook, showing direct and inherited permissions](./inheritance-drilldown.svg)

| Step | What you see | The rule behind it |
|---|---|---|
| 1 | CAN EDIT on the parent | Granted here, so it is **direct** |
| 2 | CAN EDIT on the child folder | Came from above, so it is **inherited** |
| 3 | CAN EDIT on the notebook | Inheritance goes through every level |
| 4 | A new notebook already has it | Future items inherit too |
| 5 | Trying to lower it on the child fails | You cannot take away on the child what the parent gives |
| 6 | Extra access added on the child | You can **add** on a child. It affects that folder and below, never the parent |

**Direct or inherited?** Ask: *"Was it granted on this exact object?"* Yes means direct. No, it came from a parent, means inherited.

---

## The permission levels

Each level includes everything in the levels above it in this table.

| Level | In simple words |
|---|---|
| CAN VIEW (called CAN READ in the API) | Look, but do not touch |
| CAN RUN | Also run the notebook |
| CAN EDIT | Also change the content |
| CAN MANAGE | Also change **who has access** |

The exact actions at each level, such as creating, moving or deleting items, are in the [official access control page](https://docs.databricks.com/aws/en/security/auth/access-control/).

---

## Where people get stuck

**"I want one child folder to be private, so I will lower the permission there."**
This does not work. The inherited permission still applies. Choose one of these instead:
- Keep the private folder **outside** the shared parent.
- Do not grant on the parent. Grant only on the children that should be shared.

**"I cannot remove this permission. The option is not available."**
It is probably inherited. Go up to the parent where it was granted and change it there. This also changes every other child of that parent.

**"I gave CAN EDIT on the folder, but the query says permission denied."**
Folder permissions cover notebooks and files, not data or compute. See [the three doors](../02-group-based-access/README.md#drill-down-the-three-doors).

**Before you grant on a parent, ask:** *"Am I happy for this group to have this on everything inside, including things that do not exist yet?"*

---

## Try it (10 minutes)

You need a Databricks workspace, CAN MANAGE on your own folder, and a test group.

1. Create a folder `inheritance_demo`, and inside it a folder `child_a`.
2. On `inheritance_demo`, open the sharing/permissions dialog and grant the test group **CAN VIEW**.
3. Open the permissions of `child_a`. **Expect:** CAN VIEW for the group, shown as inherited.
4. Create a new notebook inside `child_a` and check it. **Expect:** already inherited.
5. Try to remove the group from `child_a`. **Expect:** you cannot, because it comes from the parent.
6. Grant the group **CAN EDIT** on `child_a` only. **Expect:** CAN EDIT there, still CAN VIEW on the parent.
7. Delete `inheritance_demo` when finished.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What is an inherited permission?</summary>

A permission an object receives from its parent, instead of being granted on the object itself.
</details>

<details>
<summary>2. The group has CAN EDIT on the parent. You set CAN VIEW for it on one child. What can the group do in that child?</summary>

Still edit. The inherited CAN EDIT applies, so the lower grant changes nothing.
</details>

<details>
<summary>3. A teammate creates 06_Data_Governance inside Get Intelligence next month. Who must grant access?</summary>

Nobody. It inherits CAN EDIT for the Data Engineering Group automatically.
</details>

<details>
<summary>4. Interview: "How would you give a team access to a project with 50 folders?"</summary>

"I would put the folders under one parent and grant the permission once, on the parent, to the team's group. All 50 folders inherit it, and so do future ones. Before that I would check that nothing inside needs tighter access, because an inherited permission cannot be reduced on a child. Anything sensitive I would keep outside that parent."
</details>

---

Next: [02 — Group-based access management →](../02-group-based-access/README.md): we know *where* to grant. Now, *who* should we grant it to?
