---
layout: page
title: 3 EI TOC -- Detailed description, background, concepts
permalink: /3_ei_TOC/
---

[← 2 EI](/3_ei/)

_26.1228 v01_


<br>

------------------

<br>

#### This page is **a chronological history of how I studied Foundry (and why the TOC has the current structure)**

This section is organized into 3 levels (these are consecutive in time)
- **1 Mid level**. This is what original Palantir demos were. Real-world demos that were interesting apps, but...
- **2 Low level**. I created these demos to learn all of the low level details. Includes
  - Step 2: QS's
  - Step 3: Exams part1.
- **3 High level**. 
  - Step 4: pal_3b_enterprise_patterns (high level QS's)
  - Step 5: Exams part2.

**ABOUT THE EXAMS**
- Steps 2 and 4 were my originally planned low/high level demos.
- I then discovered these in Dec 26 (they appeared in Sept 26). 
- Steps 3 and 5 are the planned ZAI versions of the exam guides with
  - Demos added
  - Reorganized perhaps a bit.

<br>

------------------
------------------
------------------
------------------
------------------
------------------
------------------

<br>

## **1 Mid level**

Subsection
- **STEP1 (JUL 26): TOC section [4 (MID LEVEL) ZAI deep dives (DD’s)](/2_ei_4_dd/)"**

This is what original Palantir demos were. Real-world demos that were interesting apps, but 
  - (1) not easy sometimes to complete (without having mastered the basics first) and 
  - (2) difficult to modify or use for your own project. 
  - (3) did not focus on using FDE to create, but rather on replicating the steps
  - (4) Examples did not have any detailed steps. And FDE strained to explain or modify these (things broke easily). 



<img src="/assets/sun-79.png" alt="drones" width="50%" style="border: 1px solid #999;">

<br>

------------------

<br>

### **STEP1 (JUL 26): TOC section [4 (MID LEVEL) ZAI deep dives (DD’s)](/2_ei_4_dd/)"**

In Palantir there are several kinds of tutorials:
- Speedruns are the initial demos (D1, D2, etc) intended for beginners.
- Examples are installable tutorials.
- "Deep dives". 

I started out doing all of the above. ZAI calls all of the above "deep dives".

Some of the early demos were a real challenge (at least for me; the demo 2 docs say you need 90 minutes to complete; it took me a week to understand D2). So I initially focused on anything I could get working. I collected whatever I did into this DD section on 26.1124 (it wasn’t until then that I had a clear picture of how to organize them). 

But after doing them, 
- I was still not proficient with the dialogs and the basic low-level concepts.
- I also did not know how to use these in a real enterprise (high-level concepts). 
  - Especially how to connect FOUndry to enterprise systems.

<br>

------------------
------------------
------------------
------------------
------------------
------------------
------------------


<br>

## **2 Low level**

Subsections
- **STEP2 (Oct 26): TOC section [3 (LOW LEVEL) ZAI quick starts (Foundry basics)](/2_ei_3_qs/)**
- **STEP3 (Dec 26): TOC section [3a (LOW LEVEL) Foundry Associate Exam study guides (3 total) PART1](/pal_qs6_exams/)**

I created these demos to learn all of the low level details.
  - (1) FDE can help to do this quite well.
  - (2) You get a much quicker understanding of the capabilities of Foundry.
  - (3) You can focus on the UI's (mastering the UI's is a challenge).


<img src="/assets/sun-80.png" alt="drones" width="43%" style="border: 0px solid #999;">

<br>

------------------

<br>

### **STEP2 (Oct 26): TOC section [3 (LOW LEVEL) ZAI quick starts (Foundry basics)](/2_ei_3_qs/)**

Note:
- I decided to create QS's (LOW LEVEL).
- I have not found QS's on the Palantir site. 
- (#678 xxx)" means what section in the exam guide (explained in the next section).

- **SET 1 BASICS**
  - **(QS0) 3.1 Pipeline/Objects-DB/Workflows**     (#678 A/B)
  - **(QS1) 3.2 AI -- Inference**                   (#678 D-2)
  - **(QS3) 3.3 Framework tools (BIG OVERVIEW)**    (#678 A/B/C/D/E) 

- **SET 2 ADVANCED** 
  - **(QS4) 3.4 Automation/Agents**                 (#678 D-1)  
  - **(QS4b) 3.4b Foundry access / integration**    (#678 C) 
  - **(QS4c) 3.4c Governance/security**             (#678 E-1) 
  
- **SET 3 OPTIONAL**
  - **(QS5) 3.5 (TODO) Advanced topics**
  - **(QS6) 3.6 (FUTURE) Training/docs/support**  

<br>

------------------

<br>

### **STEP3 (Dec 26): TOC section [3a (LOW LEVEL) Foundry Associate Exam study guides (3 total) PART1](/pal_qs6_exams/)**

"The Associate exam topics provide a useful checklist of Foundry knowledge. This guide uses that checklist to review section 3’s low-level QSs, with particular attention to terminology and what it means mechanically. The guide supports both certification preparation and more precise conversations with FDE."

Note
- FOR NOW ONLY APPLICATION DEVELOPER STUDY GUIDE **#678**. 
- There 2 more (data scientist and AI dev) that I will add in the future.
- I reorganized the content into part 1 and part 2 (part 2 shown later)
- Part 1 is below. It focuses on low-level mechanics.
- FDE and I created demos in that half of the original guide.
- The numbering system 2.2, 2.3, etc are from the orignal "2. Exam domains / Domain 1, Domain 2, etc"
- Numbering (A), (A-1) etc are my numbering and conceptal breakup of the exam.
- Split into Parts 1/2 because the ms.word file surpassed the max allowed size.

```
678 PART1
  (A QS0/QS3) BASIC "DB" (objects)	
    (A-1QS0) 2.1 Ontology-1: CONTRACT // Schema Design (1-10) and Workflow Assembly (11-12)
    (A-2 TODO) Foundry internal view
    (A-3 TODO) Governance / security	
  (B QS0/QS3) WORKFLOWS	
    (B-1) 2.2: Ontology-2: Implement State changes (Action Types and Write-Back Patterns)	
    (B-2) 2.3: Ontology-3: Functions (ADD AIPLF) (TS/PY/AIPL)	
    (B-3) 2.4: Workshop (INTERACTIVE) Application Development (26.1218)	
678 PART2
  (C QS4b) EXT ACCESS
    (C-1) (READ) 2.5: OSDK, APIs, and External Applications (26.1220)
    (C-2) (WRITE) 2.2.5: Webhooks (CHAOS)
  (D) AGENTIC + AI
    (D-1) 2.6: Automate and Operational Workflows (AGENTS??)
      (D-1b QS4) 2.6.6: Automate: Demos
    (D-2 QS1) 2.7: AIP Logic and AI-Powered Applications	
  (E NO_QS) GOV/SEC	
    (E-1) 2.8: Application Security, Governance, and Operations	
```

<br>

------------------
------------------
------------------
------------------
------------------
------------------
------------------


<br>

## **3 High level**

subsections
- **STEP4 (TODO): TOC section [3b (HIGH LEVEL) pal_3b_enterprise_patterns](/pal_3b_enterprise_patterns/)**
- **STEP5 (TODO): TOC section [3c (HIGH LEVEL) EXAMs (3 total) PART 2](/pal_3c_exam_part2/)**


These demos
  - (1) Focusing on various types of apps.
  - (2) How to integrate with Foundry-external systems.
  - (3) FDE can help with this (you talk about the Enterprise and requirements, and FDE can help you).
  - **(4) You dont really need to understand so well the mid level**.



<img src="/assets/sun-81.png" alt="drones" width="33%" style="border: 0px solid #999;">

<br>

------------------

<br>

### **STEP4 (TODO): TOC section [3b (HIGH LEVEL) pal_3b_enterprise_patterns](/pal_3b_enterprise_patterns/)**

```
3b — Build business applications
3b (HIGH LEVEL) Enterprise patterns: build business applications with FDE (WIP).
  Start with business requirements and use Foundry to build practical applications and workflows 
    within existing enterprise processes. 
  Introduce the explanations needed for each construction step, 
    referring to 3a and the deep dives rather than repeating their detail.
  Outcome: business-pattern implementations, with each section recording what was built/verified and 
    what remains unfinished or untested.
```

<br>

------------------

<br>

### **STEP5 (TODO): TOC section [3c (HIGH LEVEL) EXAMs (3 total) PART 2](/pal_3c_exam_part2/)**

At first only for APPLICATION DEVELOPER STUDY GUIDE. There 2 more (data scientist and AI dev) that I will add in the future.

```
3c Foundry Associate Exam study guide PART 2 (was QS6). ZAI version of exam-guide Chapters 3–8.
  After gaining experience through 3b, work with FDE to examine those applications: 
    clarify contracts, compare design choices, diagnose failures, assess security, test recovery, and plan safe changes.
    Use the applications as concrete cases rather than relying on general discussion alone.
  Outcome: better-understood, better-tested applications and an explicit record of remaining gaps.

For the current WIP, a separate editorial note can explain that 
  3c initially uses 3a demonstrations; 
  later versions will use the 3b applications as its primary cases. 
  That drafting history need not dominate the student-facing overview.  
```

<br>

--------------------
--------------------
--------------------

<br>

26.1228 (0814, v1 26.0702)

