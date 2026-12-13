---
layout: page
title: 3.6 Foundry exam QS6's
permalink: /pal_qs6_exams/
---


<br>

#### For lab notes see **[docx #678\_pal\_foundry\_QS6-2\_exam\_app-dev\_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** 


<br>

-------------------------------
-------------------------------
-------------------------------
-------------------------------
-------------------------------

<br>


# **26.1213 chat with FDE**


i think we misunderstood each otehr before. 

#### (1) what i meant by a mini-qs was not for each bullet point, but for all of them. 
fairly brief (we are just exploring now how to do these exam quick starts.. we are testing),  
the QS is not to create a realistic app,
but a quick parth thru all of the topics in the exam. 

#### (2) later (not now) write text about all of the options.
i will explore the options gradually, piecemeal.

#### (3) gradually in each bullet point reference the other quick starts.

#### (4) you might think these exam qs's could be the first quick starts. 
the problem is that the Foundry dialogs are so complicated for a new user.
thats the real challenge for a human user. 
so we needed the previous QS's to get hands on experience..... 
and to understand that hte "rules" dialogs has nothing to do with "rules".

#### (5) "P" below means "priority".
But still lets setup a model type.... you (FDE) dont have to go thru the details of that model type,
we can later go thru it.... 
just setup something we can use for the "P" sections. 

#### (6) the "P" sections are (for now) NOT verbose/exhaustive. 
we are creating a minimal skeleton that we can "fill out" later.  

#### (7) that last "P": "given a business process and existing consumers, can I choose"
maybe a few short examples for now. 
this is perhaps the key focus of this qs.. but lets do that later.
this section might be just textual... reference previous QS's 
and also specific demos WITHOUT details.... 
just saying "at this point, you know enough to do these without a QS doc....
you just need to "seed" FDE with the right demo description and then do it".

<br>

#### 2.1: Ontology Schema Design and Workflow Assembly
- ----- GRANULAR MECHANISTIC STUFF ------------------------
  - Model object types,	
  - properties,	
  - link types,	
  - P interfaces,	
  - P shared properties, and	
  - P value types.
  - P stable identity,	
  - P appropriate cardinality, and	
  - P meaningful relationships.	
  - Assemble end-to-end operational workflows across Ontology entities, Workshop modules, Functions, Actions, and Automate steps.
  - Use Workflow Lineage to understand impact, troubleshoot access, and plan changes without breaking live consumers.	
- ---- CONCEPTUAL BIG PICTURE, PUTTING IT ALL TOGETHER -------
  - P given a business process and existing consumers, can I choose the right Ontology structure and rollout strategy?	


<br>

-------------------------------


<br>



### **FDE**
 
**Understood—I misunderstood the scope. One compact QS for all of 2.1, not a separate QS for each bullet.** We’re building a skeleton now; detailed options and conceptual scenarios come later.

## Proposed 2.1 skeleton

### 1. Minimal Ontology setup

Use two tiny types—not a realistic application:

| Type | Properties | Example records |
|---|---|---|
| **Exam21Site** | `id`, `label` | S1 / North |
| **Exam21Asset** | `id`, `label`, `siteId` | A1 / Pump / S1; A2 / Valve / S1 |

No AI, external integrations, or large property lists.

### 2. Short passes through the priority concepts

| Topic | One small observation/demo |
|---|---|
| **Shared property** | Both types use a shared label definition; their values remain independent. |
| **Value type** | A short-label constraint; demonstrate one accepted and one rejected input. |
| **Interface** | Both types implement a common “has a label” contract. |
| **Stable identity** | Rename an Asset; its ID remains unchanged. |
| **Cardinality** | One Site has multiple Assets; each Asset references one Site. |
| **Meaningful relationships** | Navigate **Site contains Assets / Asset located at Site**. |

### 3. Workflow assembly and impact

- One small Action/form interaction using the lab types.
- Inspect dependencies in **Workflow Lineage**.
- Reference existing Functions, Workshop, and Automate demonstrations rather than rebuild them unnecessarily.
- Show one additive change on a branch; leave existing consumers intact.

### 4. Decisions and rollout—later

A few short requirements, alternatives, and **“seed FDE with this demo description”** exercises. Reference earlier QSs. No exhaustive explanation now.

**For each stop:** UI location, relevant Palantir documentation, one demonstrated behavior, then move on. Gradually add cross-references and options.

## Start: establish the tiny model

Open **Ontology Manager → New → Object type** and show the **Datasource** step.

We’ll set up **Exam21Site first**, then Exam21Asset, without revisiting every object-creation option. **Existing Demo2Item, Tasks, and published applications stay unchanged.**


<br>

-------------------------------
-------------------------------
-------------------------------
-------------------------------
-------------------------------

<br>


<img src="/assets/sun-68.png" alt="/assets/dd/qs5.png" width="43%" style="border: 1px solid #999;">

- https://community.palantir.com/t/a-quick-update-on-aip-developer-tier/7404
- https://community.palantir.com/t/palantir-specialist-certification-exams-launch-on-30-september/7256 
- https://community.palantir.com/t/palantir-certifications-are-getting-a-refresh-with-a-brand-new-ai-engineer-exam-launching-3-august/7022/2 
- https://learn.palantir.com/page/associate-exam-guides 
- https://learn.palantir.com/page/palantir-data-engineer-associate-certification-exam-guide 
- https://learn.palantir.com/page/palantir-application-developer-associate-certification-exam-guide 
- https://learn.palantir.com/page/palantir-ai-engineer-associate-certification-exam-guide 


<br>

-------------------------------

<br>

26.1213
