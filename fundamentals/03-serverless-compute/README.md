# 03 — Serverless compute: interactive vs automated

[← 02 — Group-based access management](../02-group-based-access/README.md) · [All fundamentals](../README.md) · Next: [04 — Python libraries →](../04-python-libraries/README.md)

> **Remember this:** *A person starts interactive. A job starts automated.*

**What:** compute is the machine power that runs your code. With **serverless** compute, Databricks manages those machines for you. It comes in two types: **interactive**, for writing code, and **automated**, for running finished work.

**Why two types:** writing code and running production work need different things. A person wants quick answers. A nightly job wants to finish reliably while nobody is watching.

---

## Everyday picture

| Kitchen | Databricks |
|---|---|
| Test kitchen, where the chef tries a new dish and tastes it | Interactive compute |
| Main kitchen, where the approved dish is cooked for every order | Automated compute |
| The dish | Your notebook |
| A written recipe | A compute configuration |

The dish is the same. The kitchen changes when the work moves from *trying* to *serving*.

"Serverless" does not mean there are no servers. It means **you do not manage them**. You use the kitchen, and somebody else owns and maintains it.

---

## Watch it happen

![Animation: a person develops a notebook on interactive compute, then a job runs the same notebook on automated compute](./two-lanes.svg)

---

## A real situation: "I created compute, but my notebook cannot see it"

We created custom serverless configurations in Databricks Free Edition, one of them sized 2X-Large. They did not appear in the notebook's compute selector.

**The reason:** their type is **Automated**. The selector in an interactive notebook does not list them. Nothing was broken.

| Compute | Notebook development | Automated jobs |
|---|---|---|
| Default Interactive Compute | Yes | Not its intended purpose |
| Default Automated Compute | No | Yes |
| Custom Automated Compute (2X-Large) | No | Intended for automated workloads |

> **Not verified yet:** whether Free Edition allows a job to run on the custom 2X-Large configuration. *Try it* below shows how to find out.

**The lesson:** when compute is missing from a list, check its **type** before you check anything else.

---

## Drill down: a configuration is not capacity

> Creating a compute configuration does not necessarily mean that compute resources have been provisioned, or that additional free capacity has been allocated.

![Animation: a saved configuration uses no compute until a job requests it, the platform allows it, and the work runs](./configuration-vs-capacity.svg)

| Word | Meaning | Kitchen |
|---|---|---|
| **Configuration** | A saved description of the compute you want | The recipe |
| **Provisioning** | Real machines are made ready for you | Lighting the stove |
| **Capacity / quota** | How much you are allowed to use | The ingredients you have |

Writing a recipe for 100 people does not put food for 100 people in your fridge. In the same way, being able to **save** "2X-Large" does not prove that you may **run** 2X-Large.

---

## Compute sizing

Size means how much power the work can use. Bigger is not automatically better.

| Situation | Does a bigger size help? |
|---|---|
| Large data that can be split into many parts | Usually yes: more parts are processed at the same time |
| Small data | Rarely: the work is already short |
| Slow because of a bad join or uneven data (skew) | Often no: fix the query first |
| Waiting on an external API or database | No: the machine is only waiting |

**A simple method:**
1. Start small.
2. Measure how long the real workload takes.
3. Find out *why* it is slow.
4. Increase the size only if power is the problem, then measure again.

**Cost, with made-up numbers.** If a size costs twice as much per hour and finishes in half the time, the cost is about the same and you get the result sooner. If it finishes in the same time, you pay double for nothing. This is why you measure.

---

## Why keep development and automated work separate?

| If they share the same compute | If they are separate |
|---|---|
| An experiment can slow down the nightly load | They do not compete for the same resources |
| Hard to say who spent the money | Cost of each is visible |
| One size must fit both | Each gets the size it needs |
| Production depends on somebody's session | Jobs run without any person present |

Separate compute does not separate the **data**. A development notebook with access to a production table can still change it. That needs [the third door: Unity Catalog permissions](../02-group-based-access/README.md#drill-down-the-three-doors).

---

## Where people get stuck

**"My custom compute is not in the notebook list, so creating it failed."**
Check the type. Automated configurations are for jobs.

**"I created a 2X-Large, so now I have a 2X-Large machine running."**
You have a saved description. Compute is used when work runs, if your plan allows it.

**"Then notebooks cannot run on automated compute at all?"**
They can, through a **job**. What you cannot do is attach to it from the interactive selector and run cell by cell.

**"The job is slow, so let us make it bigger."**
First find the reason. A bigger machine does not repair a bad query.

---

## Try it (15 minutes)

You need a Databricks workspace. Free Edition is enough for steps 1 to 4. Its usage is limited, so keep the test tiny.

1. Create a notebook with one cell: `print("hello from compute")`.
2. Open the compute selector. **Write down** what is listed. **Expect:** no Automated configurations.
3. Run the cell. This is the interactive lane.
4. Create a job with this notebook as its task, choose the default automated compute, and run it. **Expect:** the same output, in the job run page. This is the automated lane.
5. **Open question:** change the job to the custom 2X-Large configuration and run it again. Note exactly what happens:
   - It runs: Free Edition accepted this configuration for that job.
   - It is refused: save the exact error message. It tells you which limit you met.
   - The option is missing: note that too. It is also an answer.

A successful run shows that the configuration was accepted. It does not by itself prove that you received the full 2X-Large power.

Current limits are listed in the [Free Edition documentation](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations).

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What does serverless mean?</summary>

Servers exist, but the platform manages them. You do not create, patch or shut down machines yourself.
</details>

<details>
<summary>2. Your custom compute is missing from the notebook selector. What do you check first?</summary>

Its type. If it is Automated, it is meant for jobs and is not listed for interactive notebooks.
</details>

<details>
<summary>3. You saved a 2X-Large configuration. What do you have now?</summary>

A saved description. It does not show that machines are running or that you have extra capacity.
</details>

<details>
<summary>4. A job on 10 MB of data is slow. Should you move it to 2X-Large?</summary>

Not first. With data this small, power is rarely the problem. Look at startup time, waiting on external systems, and the query itself.
</details>

<details>
<summary>5. Interview: "Why separate interactive and automated compute?"</summary>

"They have different needs. Development is a person trying things and wanting quick feedback. Production is a job that must finish reliably without anyone present. Separating them stops experiments from slowing down production, lets me size each one correctly, and makes cost visible. I develop the notebook on interactive compute, then run the same notebook as a job on automated compute. I start small and increase the size only after measuring."
</details>

---

[← 02 — Group-based access management](../02-group-based-access/README.md) · [All fundamentals](../README.md) · Next: [04 — Python libraries →](../04-python-libraries/README.md)
