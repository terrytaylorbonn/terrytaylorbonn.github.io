---
layout: page
title: Learning Foundry (the ZiptieAI approach)
permalink: /3_ei_TOC/
---



[← 3 EI](/3_ei/) (_26.1231; 26.1228 v01_)

<br>

#### **[The main challenges to learning Foundry -- An example](/2_ei_TOC_learn_challenges/)** (26.1231)

#### **[Another (very short example: user/project "scopes"](/2_ei_TOC_learn_challenges_2/)** (27.0101)

<br>

The above are examples of the biggest challenge: 
- Getting accustomed to the UI dialogs and (misleading) terminology. 

You only accomplish that (quickly) with good low-level quick starts and good docs. Thats what ZAI hopes to provide.

<br>

#### **The ZiptieAI approach to learning Foundry**
- Learn the **low-level** Foundry mechanisms → 
- understand the typical **high-level** enterprise deployment patterns → 
- specify the **requirements for your own deployement** → 
- build, connect, and verify **with FDE**


<br>

------------------

<br>

### This page is **a chronological history of how I studied Foundry (and why the TOC has the current structure)**

> This page describes the path I took; the main TOC presents the learning organization that emerged from that experience. The central narrative is: first make examples run, then understand the mechanisms, then use those mechanisms with FDE to build and critically examine business applications.

This section is organized into 3 levels (these are consecutive in time):
- **1 Mid level demos**. ZAI versions of orginal Palantir deep dives. Real-world demos that were very good mid=level demos. But I think those like myself need something different, and with FDE's help I am in the process of creating that something: Low- and high-level demos.
- **2 Low level demos**. I created these demos to learn all of the low level details. Includes
  - Step 2: **Quick starts** (low-level; ZAI/FDE/GPT originals).
  - Step 3: **ZAI version** of the Palantir official **[Application Developer Associate Certification Exam Guide](https://learn.palantir.com/page/palantir-application-developer-associate-certification-exam-guide) (part 1)**.
- **3 High level demos**. 
  - Step 4: **Foundry enterprise patterns** (high level QS's; ZAI/FDE/GPT originals).
  - Step 5: **ZAI version** of the Palantir official **[Application Developer Associate Certification Exam Guide](https://learn.palantir.com/page/palantir-application-developer-associate-certification-exam-guide) (part 2)**.

<!-- 
**ABOUT THE EXAMS**
- Steps 2 and 4 were my originally planned low/high level demos.
- I then discovered these in Dec 26 (they appeared in Sept 26). 
- Steps 3 and 5 are the planned ZAI versions of the exam guides with
  - Demos added
  - Reorganized perhaps a bit. -->

<br>

------------------

<br>

### **Why did I switch from the Palantir mid-level demos to ZAI/FDE-created low- and high-level demos?** 

_The following FDE text (from an chat at the end of this page; search for "FDE2") explains:_

**Yes—that is the overall learning progression I agree with:**

1. **Develop practical low-level fluency:** understand Foundry’s building blocks well enough to configure them, recognize problems, and follow what FDE is doing.
2. **Study high-level business examples:** see how those building blocks combine to solve meaningful enterprise problems.
3. **Create your own requirements:** describe the outcome, users, data, permitted changes, enterprise connections, and expected behavior.
4. **Build and verify with FDE:** turn those requirements into an application, connect it to the relevant systems, and test it incrementally.

The qualification is **“enough mastery to proceed,” not mastery of every Foundry feature before building anything**. Real applications will reveal additional details to learn.

> **Learn the mechanisms → understand the patterns → specify the need → build, connect, and verify with FDE.**

That gives you both the vocabulary to direct FDE and the practical understanding to evaluate its work.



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
- **STEP1 (JUL 26): TOC section [4 (MID LEVEL) ZAI versions of orginal Palantir deep dives (DD’s)](/2_ei_4_dd/)"**

There several different official Palantir tracks for those for those new to Foundry.
- [Palantir basic Foundry demos (for beginners)](https://learn.palantir.com/page/course-catalog) (see "5.2 PAL project/doc sources")
- [ZAI list of all demos (quite a large list from several sources)](https://ziptieai.com/pal_project_doc_sources/)

The Palantir basic Foundry demos (for beginners) focused on real-world demos that were interesting apps, but 
  - (1) usually not easy to complete (because as a beginner you had not mastered some very non-intuitively obvious basic aspects of working with Foundry), 
  - (2) difficult to modify or use for your own project, 
  - (3) did not focus on using FDE to create, but rather on replicating the steps (using FDE should be a central focus of your learning experience), and 
  - (4) installable examples did not have any detailed steps on how to replicate yourself (FDE strained to explain or modify these examples (things broke easily)). 


_pic1 mid-level (A typical dataset-backed path—not a mandatory pipeline for every object type)_<br><img src="/assets/sun-79.png" alt="drones" width="50%" style="border: 1px solid #999;">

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


_pic2 low-level_<br><img src="/assets/sun-80.png" alt="drones" width="43%" style="border: 0px solid #999;">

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
3a / #678 curriculum Part 1 — MS.Word file 1 sections A/B
  (A QS0/QS3) BASIC "DB" (objects)	
    (A-1QS0) 2.1 Ontology-1: CONTRACT // Schema Design (1-10) and Workflow Assembly (11-12)
    (A-2 TODO) Foundry internal view
    (A-3 TODO) Governance / security	
  (B QS0/QS3) WORKFLOWS	
    (B-1) 2.2: Ontology-2: Implement State changes (Action Types and Write-Back Patterns)	
    (B-2) 2.3: Ontology-3: Functions (ADD AIPLF) (TS/PY/AIPL)	
    (B-3) 2.4: Workshop (INTERACTIVE) Application Development (26.1218)	
3a / #678 curriculum Part 2 — MS.Word file 2 sections A/B
  (C QS4b) EXT ACCESS
    (C-1) 2.5: OSDK, APIs, and External Applications (26.1220)
    (C-2) 2.2.5: Webhooks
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
- **STEP4 (TODO): TOC section [3b (HIGH LEVEL) ZAI/FDE enterprise patterns](/pal_3b_enterprise_patterns/)**
- **STEP5 (TODO): TOC section [3c (HIGH LEVEL) EXAMs (3 total) PART 2](/pal_3c_exam_part2/)**


These demos
  - (1) Focusing on various types of apps.
  - (2) How to integrate with Foundry-external systems.
  - (3) FDE can help with this (you talk about the Enterprise and requirements, and FDE can help you).
  - **(4) You dont really need to understand so well the mid level.. FDE can guide you if you can**
    - (4a) know enough of the low level capabilities to figure out what you need and
    - (4b) convey the high level requirements to FDE 


_pic3 high-level (XTERNAL = external to Foundry)_<br><img src="/assets/sun-81.png" alt="drones" width="33%" style="border: 0px solid #999;">

<br>

------------------

<br>

### **STEP4 (TODO): TOC section [3b (HIGH LEVEL) ZAI/FDE enterprise patterns](/pal_3b_enterprise_patterns/)**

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

26.1228


<br>
<br>
<br>
<br>

--------------------
--------------------
--------------------

<br>

# **FDE FEEDBACK 26.1228 18:00**

<br>

---------------------------------
---------------

<br>

## **ME1** 
i am going back thru 2.6.6, 2.7.6,, redoing them to understand better.
i updated a page and created a new page (details below).
not looking for detailed feedback, but general sanity check.

======================================================================

I updated the main "3 EI" webpage.

.....................................

======================================================================

and i created the new /3_ei_TOC/ webpage.
pic1-3 attached..

....................................

<br>

## **FDE1**

**General sanity check: yes—the overall organization is coherent.** The new page explains *why* you moved from existing application demos, to low-level mechanics, and then toward business applications and design review. That makes the main TOC much easier to understand.

**I would keep the structure.** Before publishing, I’d clarify four substantive points—not undertake a detailed rewrite.

### 1. Distinguish curriculum Parts from Word-file volumes

The code block labels **A/B “678 PART1”** and **C/D/E “678 PART2.”** Readers could mistake that second file for **3c**, although C/D/E are still low-level exam-domain material.

Use something like:

```text
3a / #678 curriculum Part 1 — Word volume A/B
3a / #678 curriculum Part 1 — Word volume C/D/E

3c / #678 curriculum Part 2 — lifecycle, principles, and review
```

Also separate the reason for the **curriculum split** from the reason for splitting oversized DOCX files.

### 2. Refresh the older access labels

The embedded outline still contains **READ** and **WRITE**. Replace them with our newer distinction:

- **C-1 — FOUNDRY API:** accessing Foundry from application code.
- **C-2 — EXTERNAL API:** Foundry calling external systems through webhooks.

That avoids implying APIs only read or webhooks define every kind of write.

### 3. Add brief diagram qualifications

The pictures work as conceptual illustrations. Two captions would prevent overinterpretation:

- **Pic 1:** “A typical dataset-backed path—not a mandatory pipeline for every object type.” Our edit-only Asset example did not require that whole chain.
- **Pic 3:** label **XTERNAL** as **“External to Foundry”**. Those systems or model services may still be inside the enterprise.

### 4. Align the certification-track names

Your earlier banner used **Application Developer, Data Engineer, and AI Engineer**. Use those names consistently rather than “data scientist” and “AI dev.”

---

One useful opening sentence would be:

> **This page describes the path I took; the main TOC presents the learning organization that emerged from that experience.**

**The central narrative works:** first make examples run, then understand the mechanisms, then use those mechanisms with FDE to build and critically examine business applications. No major restructuring is needed.

<br>

--------------------------
--------------

<br>

## **ME2** 

so you agree with the idea that focusing first on low-level mastery of foundry, then studying high-level demos, then using that knowledge to (a) create requirements and (b) work with FDE to create a Foundry app and connect to an enterprise

<br>

## **FDE2** 

**Yes—that is the overall learning progression I agree with:**

1. **Develop practical low-level fluency:** understand Foundry’s building blocks well enough to configure them, recognize problems, and follow what FDE is doing.
2. **Study high-level business examples:** see how those building blocks combine to solve meaningful enterprise problems.
3. **Create your own requirements:** describe the outcome, users, data, permitted changes, enterprise connections, and expected behavior.
4. **Build and verify with FDE:** turn those requirements into an application, connect it to the relevant systems, and test it incrementally.

The qualification is **“enough mastery to proceed,” not mastery of every Foundry feature before building anything**. Real applications will reveal additional details to learn.

> **Learn the mechanisms → understand the patterns → specify the need → build, connect, and verify with FDE.**

That gives you both the vocabulary to direct FDE and the practical understanding to evaluate its work.