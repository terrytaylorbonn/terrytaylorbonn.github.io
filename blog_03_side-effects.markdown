---
layout: page
title: Blog 03 -- Terminology issues... its an effort to clear them up.. an example 26.1226
permalink: /blog_03_side_effects/
---

[← Blog](/blog/) 

_Extracted by GPT from DOCX: 2026-12-26 16:11:23 EST_

<br>

#### Following is from **[#678-P1-CDE-3a_pal_foundry_QS6-2_exam_app-dev_v16_26.1226.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).**


<br>

## **6 CHAT (conclusion: "side-effects" are not side-effects)**

<br>

----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------

<br>


### **ME1: i see now where you go the term "side-effect".**

it needs to be clearly stated that this is a misnomer. an incorrect term.  
but one we are stuck with.  
what it means is

- add a 2nd rule that is a webhook

<br>

#### **Yes—for our demo, the mechanical instruction is:**

<br>

#### **Add a second rule that calls a webhook after the Foundry edits.**

The **after-edits timing** is essential: adding a *Writeback Webhook* would have different behavior.

For the guide, I suggest:

<br>

#### **Add an after-edit webhook rule — Foundry label: “Side effect”**

<br>

#### **Terminology note: “Side effect” is potentially misleading here. T**

his is a separately configured external request, not something automatically caused by changing the object. The Action dispatches it after applying the Foundry edits. Failure of that request does not undo completed edits.

<br>

#### **I’d call the label misleading rather than universally incorrect, because “side effect” has an established broader meaning in programming.**

But your plain-language instruction is much clearer for explaining what the student actually configures.

<br>

----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------

<br>


### **ME2: OK, give me an example of a real side effect in Foundry**

<br>

#### **WIKIPEDIA: "A side effect in programming refers**

to any observable effect of a function or expression that occurs outside its intended output. This includes changes to variables, data structures, or interactions with external systems, such as writing to a database or modifying global state.

Key Characteristics

- Definition: A side effect occurs when a function modifies a state outside its local environment or has observable interactions beyond returning a value.
- Examples: Common side effects include modifying global variables, performing I/O operations, or altering the state of an object.
- Implications: Side effects can make code less predictable and harder to test, as they introduce dependencies on external states."

Note that in our situation we specifically call an API to make a change.

that is NOT a side effect.

<br>

#### **FDE:  The API update does meet the programming definition you quoted. The distinction is outside the returned value, not outside the programmer’s intention.**

A function can be written **specifically to perform a side effect**. “Side effect” does not mean accidental, unwanted, or indirectly caused.

<br>

**Two real examples from our Foundry demo**

| **Operation** | **Returned result** | **Observable state change—the side effect** |
| --- | --- | --- |
| Apply the label-edit Action | Execution response/success indication | The stored Asset label changes from **Valve → Valve-SE** |
| Send the MockAPI PUT | HTTP response | MockAPI’s stored text changes to **Valve-SE**, observable through a later GET |

<br>

**Both changes were explicit and intentional. Both are side effects in the general programming sense.**

Your causal observation remains correct: **the Foundry write does not inherently cause the MockAPI write.** The Action explicitly orchestrates two separate operations. That does not prevent either operation from being side-effecting.

<br>

**Why Foundry’s label is confusing**

Foundry uses **“Side Effects” more narrowly as a configuration category for after-edit follow-ups**. The primary database edit is also a side effect in general programming terminology, but Foundry places it under **Ontology Edits**.

The same external operation therefore has three descriptions:

- **Mechanism:** outbound HTTP API call.
- **Execution arrangement:** asynchronous, after-edit follow-up.
- **Programming property:** side-effecting, because it changes external state.

<br>

**I should have made that distinction clearer earlier. “After-edit external request” remains the clearer teaching label, but saying an explicitly requested API update cannot be a side effect would contradict the quoted programming definition.**

<br>

----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------

<br>


### **ME3: We did not call a function.**

<br>

#### **FDE: Correct—we did not configure or invoke a Foundry Function. This was a declarative Action, not a Function-backed Action.**

We configured:

Action submission

→ Modify the Foundry object

→ Dispatch an after-edit webhook

<br>

#### **I brought in a general programming definition and blurred it with the actual components in our demo. That was unhelpful.**

The broader term *side effect* can describe external API operations; it does not imply a Foundry Function was involved. But **the clearest description of what we built is simply “an Action with an asynchronous, after-edit external request.”** No Function analogy is needed to explain it.

<br>

----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------

<br>


### **ME4: So do you have an example of a real-side effect in Foundry?**

<br>

#### **FDE: Yes—if you mean a secondary consequence that follows automatically from another change:**

<br>

**Example: a label change makes an object disappear from an application**

Suppose a Workshop table uses this filter:

Asset label = "Valve"

You rename that Asset to **Valve-SE**.

The consequences are:

- The object no longer matches the existing filter.
- The table becomes empty if that was its only matching object.
- Controls depending on that table’s selection may become unavailable.

**You did not configure a second Action rule to empty the table or disable those controls.** Those consequences arise from the existing dependencies on the changed value.

This is a concrete Foundry failure scenario, though **we did not deliberately test that exact failure in the latest demo**. Our fixed-ID selection avoids that particular problem.

I would call this an **unintended downstream consequence** in the guide. It matches the causal meaning you have been asking for—and is different from explicitly configuring an external follow-up request.

<br>

----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------

<br>


### **ME5: Yes, that is a side-effect. I agree. But i mean give me an example of using what Foundry referes to as a "side-effect" that is really a side-effect.**

<br>

#### **FDE: Under the distinction you’re making, I don’t have a verified example. I should have said that instead of offering an example outside Foundry’s Side Effects category.**

A notification after approval would still be **another explicitly configured operation**. Offering that would not resolve your objection—it would repeat it.

What we have established is:

| **Concept** | **Example** |
| --- | --- |
| **An automatic downstream consequence of a change** | Renaming an Asset makes it disappear from an existing label-filtered view |
| **Foundry’s “Side Effects” configuration** | Explicitly dispatch an additional operation after committing the Ontology edits |

<br>

#### **Our webhook demo demonstrates the second, not the first. I cannot substantiate that these two categories coincide in an example we have examined.**

For the guide, the precise statement is:

<br>

#### **Foundry uses “Side Effects” as its label for configured after-edit follow-up operations. Do not interpret this as meaning that the object edit inherently causes those operations.**

<br>

----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------

<br>


### **ME6: Thats all i want... to understand why things are the way they are**

"Rules" are also NOT rules.   
they are sub-actions, sub-steps.

If you dont explain this, then the human reader is constantly lost.  
if you give the reason, then its all clear.   
  
again excellent demo, without a demo I never could have figure this out.

<br>

#### **FDE: Thank you. The teaching requirement is to explain what a component does—and why it is separated from the others—before relying on its UI label.**

<br>

#### **For this Action, your “configured operations/substeps” explanation is useful:**

| **Foundry label** | **Practical meaning here** |
| --- | --- |
| **Parameters** | Values supplied to the operation |
| **Submission criteria** | Checks determining whether it may proceed |
| **Rules** | Configured operations that calculate or produce changes |
| **Side Effects** | Separately configured follow-ups dispatched after the edits |

<br>

#### **The important separation is the commit boundary: the Foundry edits can be complete while an external follow-up is still pending or subsequently fails.**

That explains the behavior. The labels alone do not.

<br>

#### **I relied too heavily on those labels earlier. For future explanations, the pattern should be:**

<br>

#### **UI label → practical meaning → reason for the distinction → observable example.**

The demo made that distinction concrete—and gave us evidence rather than just terminology to memorize.



<br>


----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------


<br>



26.1226