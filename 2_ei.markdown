---
layout: page
title: "3 EI"
permalink: /3_ei/
---

_26.1127 reorganized_

<!--  (the original version (before 26.1127) of this page: **[3c Enterprise](/pal))**
layout: page
title: 3c Enterprise
permalink: /pal/ -->

<br>

#### **EI (Enterprise intelligence) focuses on Palantir Foundry** 
- Foundry is an **excellent enterprise framework** (with integrated AI) with lots of demos.
- Foundry offers a **generous free trial version**. 


<br>

------------------

<br>

<!-- 
**Your goal** (even if you don't know it yet) 
- is **not to master Foundry** (working without docs or assistance is old-style pre-AI), 
- but rather **to learn**
  - **what Foundry can do** and
  - **how Foundry can do it**
- so that you 
  - **know what problems Foundry can solve** and
  - **can work with FDE** (Foundry's AI tool) to get the job done (even for problems you dont fully understand).
  
**Knowing the needs of your enterprise** takes priority over programming expertise (welcome to the AI age).

<br>

------------------

<br>  -->

**To learn Foundry BASICS:**
- **Review basic concepts** (rewritten 26.1117)
- **Sign up for Foundry** as described in section 2. 
- Follow the section **3 ZAI quick starts** learning path. For the first week focus on 2 skillsets:
  - **Using FDE**
  - **Navigating the applications and dialogs**. It takes weeks to master the basics (UI, workflows, terminology, core concepts, etc). **ZAI substantially minimizes the learning curve**.
- Then **3a Foundry Associate Exam study guide PART1 (was QS6).** 

<br>

------------------

<br>

#### **TOC**

<!-- _**To get started ASAP with Enterprise AI programming using Foundry**, sign up to Foundry (2), then do the ZAI tutorials (3) start to finish (while referring often to the core concepts (1))._ -->

- **BASICS**
  - **1 Concepts** (rewritten 26.1117)
  - **2 Foundry free tier sign up** 
  - **3 (LOW LEVEL) ZAI quick starts (Foundry basics)**
  - **3a Foundry Associate Exam study guide PART1 (was QS6).** Review Foundry terminology and concepts after the low-level QSs. Plain-language explanations, references to completed demos, and markers for further study help prepare for the exams and support clearer discussions with FDE.
- **ADVANCED**
  - **3b (HIGH LEVEL) pal_3b_enterprise_patterns (WIP)** (v1 26.1215)
  - **3c EXAM PART 2 (TODO)** (26.1218 v1)
  - **4 (MID LEVEL) ZAI deep dives (DD's)**. These consist of 
    - ZAI versions of Palantir Foundry Speedruns, deep dives, (installable) examples, etc.
    - Original ZAI DD's (created with help of FDE)
- **OTHER**
  - **5 Project/doc sources** (Foundry and ZAI)

<!-- - **3a Foundry Associate Exam study guide (was QS6)**. Exam guide was moved here because its really about reviewing low level stuff, and focused a lot on **TERMINOLOGY**. This is the logical next step after having done the low-level QS's. And you might need that term expertise to talk more accurately with FDE while doing patters (the next section). -->

<br><br>

--------------------
--------------------
--------------------
--------------------
--------------------
--------------------

<br>

## **[1 Concepts](/pal_concepts_all/)**

<br> 

**General Foundry concepts:**
- Foundry represents the **logical culmination of ZiptieAI**.
- Foundry is a **modern enterprise platform** for data integration, ontology, analytics, applications, **AI assistance**, and governance.
- Foundry takes a **very practical no-nonsense approach to AI in the enterprise** (Foundry was a market leader over 20 years ago, long before AI).
- Palantir offers a **generous Foundry free trial**.
- Foundry's **built-in AI assistant (FDE)** makes hands-on self-study practical.

<br>

**For Enterprise Intelligence (centered on Foundry) there are 6 main concepts** (click on heading above for details):

- **1 Workflows**
- **2 Models -- Inference**
- **3 Framework tools** 
- **4 Agents** 
- **5 Models -- Training**<br><br>_6 main concepts_<br><img src="/assets/sun-66.png" alt="drones" width="69%" style="border: 3px solid #999;"><br><br>

<!-- Old links (before 26.1127)
  - **[3b Workflow platform](/3.3-ai-projects/)** (such as n8n) demos of practical agentic AI applications. _The workflow platform controls the architecture._
  - **[3c Enterprise AI](/pal/)** demos (**current focus is on Palantir**). _The enterprise platform controls almost everything. -->


The **ZAI take on Ontology** (the most talked about aspect of Foundry; see diagram below):
- **Pipelines convert input data into clean datasets**. 
- **Clean datasets "back" (are the input data for) the ontology** 
- **Ontology contains persistent Object types, action types, and link types** (analogous to backend persistent objects).
- **Ontology has an "API"** that is analogous to a **REST API**.
- The **Ontology API can be called by existing tools or a UI** that you create.
- **Foundry conceptual organization**
  - Palantir: NORTH, ONTOLOGY, and SOUTH. 
  - **ZAI: NORTH, EQUATOR (includes ontology), SOUTH, and XTERNAL**.<br><br>_**ZAI: Ontology is in EQUATOR**_<br><img src="/assets/sun-67.png" alt="drones" width="53%" style="border: 3px solid #999;"><br><br>

There is a lot of very valuable functionality beyond that simple summary above (especially with governance and security). **But the core gist really is that simple.** 


<br><br>

--------------------
--------------------
--------------------
--------------------
--------------------
--------------------

<br>

## **2 Foundry free tier sign up**

<br>

I did not record how I signed up, and its not a process I can repeat. But I can tell you the following:
  - **You must be in a country that PAL supports** (thats only a few countries).
  - **You can NOT use a VPN**.
  - **You must have a passport or some picture ID of good enough quality for facial recognition verification**. My passport is almost 10 years old, but it still worked.
  - **You need a camera on your PC to take a pic of yourself. PAL will compare your ID and the pic.**
  - I think you need a **mobile phone number** (and email).

<img src="/assets/pal_10_08.png" alt="drones" width="37%" style="border: 1px solid #999;"><br>

<br><br>

--------------------
--------------------
--------------------
--------------------
--------------------
--------------------

<br>

## **3 (LOW LEVEL) ZAI quick starts (Foundry basics)**

<br>

The list is short and does not include a separate entry for "ontology". "QS0" etc refers to the quick start for each list entry. **The human-generated text below reflects the unique ZAI take on AI LLMs in general**. [unique ZAI take on Foundry functionality](/index_GNESX/).

These quickstarts are the most effective method to get started with Foundry (consider using the **[MS Word docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** files as a template for your own lab notes):

<!---- **3.1 QS0: Workflows (no AI)**. Detect/analyze haystack needles 1 (install a Foundry example) (26.1119) (QS0 was originally QS2). 
- **3.2 QS1: Models - Inference (AI)**. Detect/analyze haystack needles 2 (start from scratch) (26.1113). 
- **3.3 QS3: Framework tools** (Broaden your Foundry skills (WIP)).
- **3.4 QS4: (TODO) Agents**

 **3.5 QS5: (TODO) Models - Training**<br><br>_**Section 3. ZAI QUICKSTARTS:** NESX (NORTH, EQUATOR, SOUTH, XTERNAL) and the main quick start phases (3.1 WORKFLOW ... 3.5 MODELS TRAINING)_<br><img src="/assets/sun-65.png" alt="drones" width="69%" style="border: 3px solid #999;"><br><br>

 - **3.4b QS3b: (WIP) Complete overview of foundry tools (65 apps)** (26.1127) -->



<!-- - Foundry is an **excellent enterprise framework** (with integrated AI) with lots of demos.
- Foundry offers a **generous free trial version**. 

For Enterprise Intelligence (centered on Foundry) there are 6 main concepts (click on heading above to see details):-->

- **3.0 Corequisites (primarily FDE)** (26.1120). Topics to at least be aware of while you are doing the tutorials.
- **Setup the core runtime workflow (GNESX) chain:**
  - **3.1 Workflows (QS0)**. Much of the core intelligence ("alpha") of the enterprise is defined in business processes and workflows. QS0 detects needles in haystacks of data (without AI).
  - **3.2 Models -- Inference (QS1)**. AI recently became a helpful assistant in the enterprise. AI also introduced new "sovereignty" risks and vulnerabilities. QS1 shows how Foundry supports external AI while minimizing risk.
  - **3.3 Framework tools (QS3)**. A guided tour of the many Foundry tools (called "applications" in Foundry). 
  - **3.4 Agents (QS4)**. Agents (procedural logic) must make decisions / take actions based on unreliable LLM responses (based on probabilities computed by input classification algorithms -- not intelligence).<br><br>_**Section 3. ZAI QUICKSTARTS:** NESX (NORTH, EQUATOR, SOUTH, XTERNAL) and the main quick start phases (3.1 Workflows ... 3.4 Agents)_<br><img src="/assets/sun-65.png" alt="drones" width="69%" style="border: 3px solid #999;"><br><br>  


- **Beyond the core workflow chain:**
  - **3.4b Deployment (QS4b)**. How to deploy and maintain what we have created. 
  - **3.5 Advanced topics (QS5)**.  Models and cipher.
  - **3.7 Training/docs/support (QS7).** Generating training material (Foundry walkthroughs, installable examples, etc), docs, and support. 


<!--  To learn how to produce  how to teach others (this is not the most complicated, but its what most students care about the least).

Note: Quick starts, tutorials, etc in the past needed to provide all the details to learn a new SW tool. But things have changed in the AI age. 
- You will work with FDE to do these demos. 
- All you really need from the docs are (1) what prompts to ask and (2) conceptual explanations. 
- The prompts in ZAI tutorials are sometimes not text, but screenshots. FDE and I would often have long discussions with a very specific pattern: (1) FDE tells me what to do, (2) I post a screenshot of the results (no text), and repeat. 
- In the future, Foundry will probably be able to see your screen (you wont have to paste screenshots) and you will have audio chats. Foundry might even do all keyboard and mouse work.


Note: In Palantir docs
- The initial demos (D1, D2, etc) were called "speedruns". These were actually deep dives.
- There were no quick starts.  -->


<br>

--------------------

<br>

#### **[3.0 Corequisites (primarily FDE)](/pal_fde/)** (26.1125)

_**[Single source docx #685](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** (markdown and PNG's extracted by ChatGPT)._


Knowing how to use FDE (Forward Deployed Engineer, Foundry's excellent AI assistant) is the most important skill you will learn. There also a few other things to keep in mind while working with Foundry.

  - Quick demo of a **realistic real-world demo whose technical details you probably don't understand** (finding matching intelligence records in a large set of data) and 
  - **You don't need to understand (fully) the technical details** thanks to FDE.
  - The **QS0 algorithm does not require AI** to get the job done (Palantir's original mission; Palantir was founded 25 years ago, before today’s generative-AI/LLM era). 
  - Intros haystack datasets, pipeline (that detects needles), and objects/maps/UI for display of needles.     

_The FDE error that you will run into sooner or later (a show stopper; without FDE you are going nowhere)_<br><img src="/assets/RETL-0.png" alt="drones" width="46%" style="border: 1px solid #999;"><br>

<br>

--------------------

<br>

#### **[3.1 QS0: Workflows (Detect/analyze haystack needles without AI) (install a Foundry example)](/pal_qs0/)** (26.1126)

_**[Single source docx #686](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** (webpage markdown and PNG's are extracted by ChatGPT)._

In QS0 (originally QS2) you install a Foundry "needle in the haystack" real-world Example, then rebuild it yourself.  
- The haystack: a collection of data records imported into Foundry.
- The needle: any record whose text or numeric properties match criteria expressed in a user prompt.

QS0 uses a real world example, but is a simpler demo than the next QS1 (that focuses on the mechanics of Foundry):
- Ch1: First steps (sign up/in, FDE)
- Ch2: PAL Example (real-world) install. The large and complex (haystack) dataset demonstrates the power of PySpark.
- Ch3/4: Pipeline (no-code) filters out the chaff (everything but the needles). Input 2 raw datasets (haystack, 5K rows) and outputs (needle, 4 rows) dataset.
- Ch5: Very basic ontology (a single object type, no actions, no links). 
- Ch6. Display the needle dataset in the Maps tool.
- Ch7. Create a custom UI to display the needle dataset (display only; no actions in QS0).


_(This diagram is a first draft by GPT)_<br><img src="/assets/dd/qs0.png" alt="drones" width="88%" style="border: 1px solid #999;">


<!-- 
<img src="/assets/ALL-02bbb.png" alt="drones" width="68%" style="border: 1px solid #999;"> -->

<img src="/assets/sun-59.png" alt="drones" width="88%" style="border: 1px solid #999;">


<br>

--------------------

<br>

#### **[3.2 QS1: Models - inference (Detect/analyze haystack needles using AI) (start from scratch) (26.1113)](/pal_693_qs/)**

_**[Single source docx #693](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** (webpage markdown and PNG's are extracted by ChatGPT)._


  - A non-realistic demo that focuses on mechanical details. 
  - Intros AI, actions, automation/scheduling, and governance. 

QS1 is also a “needle in the haystack” demo (using Foundry to identify records that match user-defined criteria), but
- Ch1: MockAPI (very simple external datasource that you control).
- Ch2/3/4: AI. MockAPI records are very few and simple. But the messy human language content is not simple for a computer without AI. This is core reason AI is used in Foundry.
- Ch5/6: Actions. AI calls actions to create ontology objects.
- Ch7/8/8a: Automation (scheduling dataset updates and updating objects).
- Ch8b: Governance (access control, monitoring (especially of AI), etc).

How QS1 differs from QS0: 
- Focuses on Foundry mechanics and workflows (a small dataset, not a real-world search demo).
- Python scripts replace the pipeline.
- Actions, AI (AIPL and functions), automation and governance.



_Example workflow diagram (a first draft by GPT)_<br><img src="/assets/dd/qs1.png" alt="drones" width="84%" style="border: 1px solid #999;">


<!-- _Example workflow diagram_<br><img src="/assets/sun-55mmm.png" alt="drones" width="84%" style="border: 1px solid #999;">
-->

_Runtime Automation example (Foundry checks for updates in the external data source)_<br><img src="/assets/sun-55.png" alt="drones" width="68%" style="border: 1px solid #999;">

<br>

---------------------------

<br>

#### **[3.3 QS3: Framework tools (WIP)](/pal_693_dd/)** (26.1124)

_**Single source docx's:**_ 
-	D1: Import and transform data _(**[#692\_pal\_foundry\_d1\_data\_xforms\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**)_
-	D2: Create object types and links from datasets _(**[#691\_pal\_foundry\_d2\_linked\_objects\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**)_
-	D3: Interact with linked objects through the UI _(**[#690\_pal\_foundry\_d3\_ui\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**)_
-	D4: Use Actions to change objects through the UI _(**[#689\_pal\_foundry\_d4\_actions\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**)_
-	D5: Combine objects, AI, Actions, and human review _(**[#688\_pal\_foundry\_d5\_ai\_human\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**)_
-	D6: Operate and govern the overall workflow _(**[#687\_pal\_foundry\_d6\_governance\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**)_
-	**QS3 tools**_(**[#684\_pal\_foundry\_QS3\_fde\_tools\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**)_


<!--  Broaden your Foundry skills -->


QS0 and QS1 introduced Foundry through a focused goal: find the “needle in the haystack.” **QS3 broadens that foundation, accelerating your discovery of more Foundry apps**, capabilities, and techniques. 
  - More step by step directions for more Foundry functionality and algorithms (like the other two QS's).
  - Suggesting "inline" (while you are doing QS3) various topics to study in more depth.


QS3 will have small, connected exercises retain the step-by-step Quick Start style, showing what each tool does, where it fits, and how to verify the result.  
  - A1 Office (a few examples)
  - A2 Backend (EQUATOR)
  - A3 Haystack needles
  - A4a Inference (AI)
  - xxA4b Training (AI) (QS4)
  - A5 Governance / security
  - xxA6 Agentic (central loop) (QS4)

<!-- QS3 will also focus on introducing as many of Foundry "apps" (tools) as possible.<br>_Foundry’s application landscape—approximately 65 apps in the environment shown._<br><img src="/assets/sun-63.png" alt="drones" width="24%" style="border: 1px solid #999;"> -->


<!-- please create your best diagram for the attached.
"xx" means will not do in qs3.
(will do this in qs4).
remember we have the North / equator / south idea. 
north is analytics, ui, etc.
south is external data, models, etc.
and we have 65 foundry "apps" (tools; I call apps what you create using foundry) -->



_(this diagram is a first draft by GPT based on the text above)_<br><img src="/assets/dd/qs3.png" alt="drones" width="80%" style="border: 1px solid #999;">

_Runtime example ("Generate suggestion" means AI generates)_<br><img src="/assets/sun-64.png" alt="drones" width="72%" style="border: 1px solid #999;">


<!-- 
_Foundry deep dive master diagram_<br><img src="/assets/DD_master_diagram.png" alt="drones" width="80%" style="border: 1px solid #999;"> -->

<br>

---------------------------

<br>

<!--  #### **[3.4b (TODO) QS3b: Complete overview of foundry tools (apps)](/pal_qs3b/)** (26.1127)

- QS3b
- projects/apps

<br>

---------------------------

<br> -->

#### **[3.4 QS4: Agents](/pal_qs4/)** (26.1125)

_**[Single source docx #683](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** (webpage markdown and PNG's are extracted by ChatGPT)._

_(GPT draft diagram)_<br><img src="/assets/dd/qs4.png" alt="drones" width="73%" style="border: 1px solid #999;">

<br>

---------------------------


<br>


#### **[3.4b QS4b: Deployment and usage (WIP)](/pal_qs4b_deploy/)**


_**[Single source docx #682](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** (webpage markdown and PNG's are extracted by ChatGPT)._


Various ways to deploy apps for end users.


_QS4b — Deployment and Usage: Six Ways to Use Foundry (diagram generated by FDE/GPT)_<br><img src="/assets/qs4b/deploy_qs4b_overview.png" alt="xxx" width="100%" style="border: 1px solid #999;">

FDE comments on GPT diagram: 
- **Yes—the resolution is sufficient, and the diagram is conceptually sound.** It correctly separates creation/publication from runtime, places the widget in the browser, and shows selection binding followed by an OSDK read.
- **One small factual correction:** the Object Table box lists **I1, I2, I3, I4**. Our demonstrated set was **I1, I2, I4, I5**.
- Otherwise, **no substantive correction needed**. The numbered flows and main takeaway match what we demonstrated.

<br>

---------------------------


<br>

#### **[3.5 QS5: Advanced topics (model training, Cipher) (TODO)](/pal_qs5_advanced/)**

_**[Single source docx #681 (TODO)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** (webpage markdown and PNG's are extracted by ChatGPT)._


- **Models -- Training**. Training = programming the LLM transformer classification algorithms. Foundry can train custom LLMs and deploy internally (avoiding the security risks of external LLMs).
- **Cipher**.

_(need a diagram)_<br><img src="/assets/dd/qs5.png" alt="/assets/dd/qs5.png" width="73%" style="border: 1px solid #999;">

<br>

---------------------------

<br>



#### **[3.7 QS7: Training/docs/support (FUTURE)](/pal_qs6_support)**

_**[Single source docx #680 (TODO)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)** (webpage markdown and PNG's are extracted by ChatGPT)._

- Generating training stuff (walkthroughs, etc), docs, support. 
- For the student to understand how to teach others (this is not the most complicated, but its what most students care about the least).

_(need a diagram)_<br><img src="/assets/dd/qs6.png" alt="/assets/dd/qs6.png" width="73%" style="border: 1px solid #999;">


<!-- 
- **Beyond the core workflow chain:**
  - **3.4b Dev and CI/CD (QS4b)**. All dev tools (GIT, etc). How to deploy and maintain what we have created. 
  - **3.5 Advanced topics (QS5)**.  Not simple add-ons.
    - **Models -- Training**. Training = programming the LLM transformer classification algorithms. Foundry can train custom LLMs and deploy internally (avoiding the security risks of external LLMs).
    - **Cipher**.
  - **3.6 Training/docs/support (QS6).** Generating training stuff (walkthroughs, etc), docs, support. For the student to understand how to teach others (this is not the most complicated, but its what most students care about the least).

#### **Part 3 section 4 includes deep dive tutorials (industry examples)**
- ZAI-modified original Palantir Foundry demos/examples/speedruns/deep-dives etc and 
- ZAI original DIY deep dives<br><br>_**Section 4. ZAI DEEP DIVES:** Inventory of all tutorials (working list) (NOTE: THIS IS GPT-GENERATED ROUGH DRAFT)_<br><img src="/assets/dd/dd_4.7.png" alt="drones" width="77%" style="border: 3px solid #999;"><br>

-->

<br><br>


--------------------
--------------------
--------------------
--------------------
--------------------
--------------------

<br>


## **(FDE VERSION) [3a Foundry Associate Exam study guide PART1 (was QS6)](/pal_qs6_exams)**

**26.1217 — Work in progress. Independent study guide.**

The Associate exam topics provide a useful checklist of Foundry knowledge. This guide uses that checklist to review section **3’s low-level QSs**, with particular attention to **terminology and what it means mechanically**.

For each topic:
- Explain the exam wording in plain language.
- Describe what calls what, how data moves, and what changes.
- Reference demos we have completed.
- Mark gaps for later research or a small demo.

The approach is **a quick overview first, followed by deeper investigation of marked topics**.

Use this after the basic QSs and revisit it as needed. Then explore **3b Enterprise Patterns** to understand where Foundry fits into existing systems. Section **4’s deep dives** provide more detailed implementation examples.

The guide supports both certification preparation and more precise conversations with FDE.

<!--

FDE: I think moving the guide to 3a makes sense. It now has a clear role between learning individual tools and reasoning about enterprise patterns.

Its strongest contribution is translating terminology into mechanisms, supported by examples you actually tested. That is useful beyond certification—and more distinctive than another collection of exam notes.

Two qualifications:

It is more than a low-level review. The exam topics also cover design choices, security, testing, and operations. “Terminology and concept review” describes it better.
Treat the sequence as guidance, not a prerequisite chain. Readers may explore 3b first to understand the purpose, then return to QSs and 3a—as you found helpful yourself.
For a potential employer, the strongest evidence is the distinction you’re documenting between explained, demonstrated, and still unverified.

I’d keep predictions about AI replacing mid-level implementation outside the 3a introduction. The guide’s concrete value stands without that prediction.

-->


<br><br>

## **(MY VERSION) [3a Foundry Associate Exam study guide (was QS6)](/pal_qs6_exams)**

26.1217: Exam guide was moved here because 
- its really about reviewing low level stuff, and focused a lot on **TERMINOLOGY**. 
- This is the logical next step after having done the low-level QS's. 
- And you might need that term and concept expertise from studying the exam guide to talk more accurately with FDE while doing patterns (the next section).

26.1215: I am currently (26.1216) writing basically a study guide for the Foundry associate exams.
- These are exams, not for learning, but testing.... but they provide a good overview of all basic concepts.
- I have not found any really useful teaching aids for these exams. 
- SO I am working with FDE to try to create this **"3a Foundry Associate Exam study guide (was QS6)"** basically as a review of the QS's from section **"3 (LOW LEVEL) ZAI quick starts"**.
- 3a will also add QS demos for any topics that were not covered in 3.
- I think you'd want to this after you have studied the low-level (QS's) and high-level (enterprise patterns).
- Certification is quite a good idea. 
- AFter this section 3a comes **"3b (HIGH LEVEL) Enterprise Patterns"** that take you to the top level, giving examples of realistic Enterprise patterns and a Foundry demo app.
- then **"4 (MID LEVEL) ZAI deep dives"**.  
  - these are the standard Palantir demos. They are great demos, and I spent a lot of time on them when i started with Foundry.
  - Originally i planned to simply document these mid level demos. 
  - But I think their mid-level focus is not what you really need. This is the level that will be most replaced by AI 
  - you need to do the low level to really understand concepts and what Foundry can do, and high level to know what to tell Foundry to do, but tht mid-level range will be totally run by AI (not sure abou that, but thats my best guess right now)





<br><br>

--------------------
--------------------
--------------------
--------------------
--------------------
--------------------


<br>


## **[3b (HIGH LEVEL) pal_3b_enterprise_patterns (WIP)](/pal_3b_enterprise_patterns)** (26.1215 v1)

_(ref "4 deep dives" in this section)_

<br><br>


--------------------
--------------------
--------------------
--------------------
--------------------
--------------------

<br>


## **[3c (HIGH LEVEL) EXAM PART 2 (TODO)](/pal_3c_exam_part2)** (26.1218 v1)

_xxxxxxxxxxxxxx_

<br><br>


--------------------
--------------------
--------------------
--------------------
--------------------
--------------------

<br>


## **4 (MID LEVEL) ZAI deep dives (DD's)**

> It was a challenge for me to figure out the learning path (there were many forks in the path) and the concepts when I started with Foundry. Some of the early demos were a real challenge (at least for me; the demo 2 docs say you need 90 minutes to complete; it took me a week to understand D2; this is one reason I created the QS's). So I initially focused on anything I could get working. I collected whatever I did into this DD section on 26.1124 (it wasn't until then that I had a clear picture of how to organize them). It will take a bit of time to get everything organized.

In Palantir there are several kinds of tutorials:
- Speedruns are the initial demos (D1, D2, etc) intended for beginners.
- Examples are installable tutorials.
- "Deep dives". 

ZAI calls all of the above "deep dives" and organizes (ZAI versions of) them and ZAI original deep dives (created with the help of FDE) into the following categories:

- **4.1 Office**. FDE added this section; for now its empty and not a priority.
- **4.2 Backend (EQUATOR)**. What is "ontology"? Its basic the objects in the backend you build in Foundry. And it only a part of what ZAI calls the "equator" (Foundry diagrams have north/ontology/south; ZAI replaces south with equator that contains the ontology).
- **4.3 Haystack needles**. This is why Palantir was founded. 9/11 occurred because the intelligence that raised alarms got stuck in a giant human bureaucracy. Palantir's job was to make sure that did not happen again. ZAI refers to this as find the "needle in the haystack". The original Foundry did this without AI.
- **4.4a Inference (AI)**. Use AI as an assistant in Foundry.
- **4.4b Training (AI)**. Train and deploy models in Foundry.
- **4.5 Governance / security**. Protect enterprise data by tracking everthing.
- **4.6 Agentic (central loop)**. Creating a central execution loop that runs 24/7.

The last section is the inventory of all tutorials (working list)
- **4.7 Planning list**.<br><img src="/assets/dd/dd_4.7.png" alt="drones" width="62%" style="border: 1px solid #999;"><br>


<!-- - **4.3 ZAI versions of the core ~8 Foundry getting started demos**. The core demos (speedruns) meant for beginners. (2b.4)
- **4.4 ZAI versions of PAL Examples (installable)**. Real-world demos. ZiptieAI uses one of these demos as the very first demo for beginners. (2b.5) -->

<br>

---------------------------

<br>

#### **[4.1 Office](/pal_4.1_a1_office/)** (v1 26.1124)

_This section currently has no examples_.

Organize work, collect information, review decisions, and produce reports.
- Put incoming tasks into a prioritized inbox and notify their assignees	Dynamic inbox and Action notifications.
- Guide someone through submitting a complete record with attachments	Guided forms and questionnaires.
- Generate a report for a selected record or investigation	Notepad Templates.
- Approve a proposed change and send it back to an external system	Writeback-enabled decision support.

<img src="/assets/dd/dd_4.1.png" alt="drones" width="61%" style="border: 1px solid #999;"><br>

<br>

---------------------------

<br>

#### **[4.2 Backend (Equator)](/pal_4.2_a2_equator/)** (v1 26.1124)

Ingest, transform, store, represent, link, and change data. The core of any data processing app:
- Pipelines.
- Ontology (joins, objects, links, Actions).
- Functions. 

<img src="/assets/dd/dd_4.2.png" alt="drones" width="61%" style="border: 1px solid #999;"><br>


<br>

---------------------------

<br>

#### **[4.3 Haystack needles](/pal_4.3_a3_haystacks/)** (v1 26.1124)

Filtering out data from a large dataset (similar to the QS0 and QS1). Find relevant records, relationships, events, or anomalies.

<img src="/assets/dd/dd_4.3.png" alt="drones" width="61%" style="border: 1px solid #999;"><br>


<br>

---------------------------

<br>

#### **[4.4a Inference (AI)](/pal_4.4a_a4a_ai_inference/)** (v1 26.1124)

Apply an existing model.


<img src="/assets/dd/dd_4.4a.png" alt="drones" width="48%" style="border: 1px solid #999;"><br>


<br>

---------------------------

<br>

#### **[4.4b Training (AI)](/pal_4.4b_a4b_ai_training/)** (v1 26.1124)

Train an existing model (using Foundry tools).


<img src="/assets/dd/dd_4.4b.png" alt="drones" width="48%" style="border: 1px solid #999;"><br>


<br>

---------------------------

<br>

#### **[4.5 Governance](/pal_4.5_a5_governance/)** (v1 26.1124)

Control access and changes; inspect evidence and recover safely.

<img src="/assets/dd/dd_4.5.png" alt="drones" width="61%" style="border: 1px solid #999;"><br>


<br>

---------------------------

<br>

#### **[4.6 Agentic](/pal_4.6_a6_agentic/)** (v1 26.1124)

Interactive, event-triggered, or continuously hosted workflows, including model-directed tool use.

<img src="/assets/dd/dd_4.6.png" alt="drones" width="61%" style="border: 1px solid #999;"><br>


<br>

---------------------------

<br>

#### **[4.7 Planning list](/pal_3.6_target_apps/)** (v1 26.1123)

The master planning list of all deep dives. 

<img src="/assets/dd/dd_4.7.png" alt="drones" width="71%" style="border: 1px solid #999;"><br>


<br><br>

----------------------------------------
--------------------
--------------------
--------------------
--------------------
--------------------

<br>

## **[5 Project/Doc sources](/pal_project_doc_sources/)**

- **5.1 ZAI doc sources (docx, gdrive, this site, etc)** 
- **5.2 PAL project/doc sources**<br>_palantir.com/docs/foundry (this section provides an overview of Palantir Foundry docs)_<br><img src="/assets/777_444.png" alt="drones" width="88%" style="border: 1px solid #999;"><br>

<br>

-------------------------------
-------------------------------
-------------------------------
-------------------------------
-------------------------------
-------------------------------

<br><br>

26.1215 (0814, v1 26.0702)

