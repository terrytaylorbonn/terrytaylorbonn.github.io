---
layout: page
title: Another (very short) example -- user/project "scopes"
permalink: /2_ei_TOC_learn_challenges_2/
---

[← Learning Foundry (the ZiptieAI approach)](/3_ei_TOC/) (_27.0101 v01_)

<br>

Whats the problem?

Security "scope" is not a "scope". And that is quite confusing.

https://www.palantir.com/docs/foundry/automate/history-visibility-and-scope 

<img src="/assets/sun-92.png" alt="drones" width="80%" style="border: 1px solid #999;">


**For details**
- **See docx [#678\_pal\_foundry\_3a\_exam\_app-dev\_P1-CDE\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**. Search for "2.8.8" (section 2.8.8).


<br>

------------------

<br>

ME: the scope still confuses me....
USER
PROJECT

"scope" the word suggests that these settings only affect the USER or the PROJECT.
I think we have another terminology issue here


FDE:

**The missing words are “scope of what?”** For the question we’re investigating, it means **who may access the automation’s execution records**—not which user or project the automation changes.

Read the choices as:

| UI label | Plain-English meaning |
|---|---|
| **USER** | **Owner-private execution history** |
| **PROJECT** | **Shared execution history**, accessible to eligible viewers under the applicable permissions and marking conditions |

That is how Automate documents this distinction. :citation[Security / Automation scoping]{path="foundry/automate/security" section="Automation scoping"}

### In your example

- **Owner = Terry:** the Function effect executes using Terry’s authority.
- **User scope:** another person does not gain access to its execution details merely because they can open the automation.
- **Project scope:** execution history can be shared; it does **not** make everyone an owner or grant unrestricted data access.

**Neither choice means “only modify this user” or “modify the entire project.”**

For this part of your guide, a clearer explanatory heading is:

> **Execution-history access: owner-private versus shared**

Project-scoped execution also involves configured resource/security requirements, so it is not simply an unrestricted “make logs public” switch. But **private versus shared history** is the distinction relevant to your third question.

<br>

------------------

<br>

"Automation history visibility and scope
Automations can be configured with different scoping options that determine who can access run history for action and Logic executions."

thats NOT scope.

scope suggests that it applies only to the user, or to the entire project.



The bare labels can certainly read that way—as the extent of what the automation affects. They do not identify what is being scoped.

For the passage you quoted, clearer wording is:

Who can read the execution history?

Owner-private — UI label: User scope.
Shared, subject to permissions and markings — UI label: Project scope.
This is not “affect only the user” versus “affect the entire project.”

In your guide, we should name the actual controlled thing—execution-history visibility—first, and retain the product labels only so readers can locate the setting.



<br>

------------------

<br>

FDE: 

**By learning the behavior first, then learning which label the guide uses for it. The frustrating part is that this adds a translation task on top of learning Foundry.**

For this example, the useful knowledge is:

```
Trigger: what starts the run.
Owner: whose authority performs the work.
History visibility: who may inspect the execution records.
Then attach the UI vocabulary: Automate’s “User scope / Project scope” concerns that execution-history access boundary.
```

For exam preparation, your notes can use:

Exact term → meaning in this feature → demonstrated example.

The “in this feature” matters: scope in token authentication is not automatically the same setting as scope in Automate.

We have the study-guide wording, not the actual exam questions, so I cannot judge how clearly the exam asks this. But difficulty decoding a label is not the same as failing to understand the mechanism. Your demonstrations and plain-English explanations are the right foundation for answering scenario questions.


<br>

------------------

<br>


ME: sorry if you already told me , but what should be title?
for 
2.8.8 — Execution scope and identity (QS4-4_ScheduledTaskLookup)

FDE: 2.8.8 — Automations: whose permissions are used and who can read the run history (QS4-4_ScheduledTaskLookup)

<br>

------------------

<br>