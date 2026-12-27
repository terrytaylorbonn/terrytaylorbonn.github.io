---
layout: page
title: "3 QS"
permalink: /2_ei_3_qs/
---


<!--  (the original version (before 26.1127) of this page: **[3c Enterprise](/pal))**
layout: page
title: 3c Enterprise
permalink: /pal/ -->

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


#### **[3.4b QS4b: Foundry access, integration, and usage (WIP)](/pal_qs4b_deploy/)**

Using Foundry within a target enterprise (title change 26.1227;was "Deployment"). 

Covers native user access, custom applications, scripts, outbound calls, and data connections without implying an infrastructure-installation guide.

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


-------------------------------
-------------------------------
-------------------------------
-------------------------------
-------------------------------
-------------------------------

<br><br>

26.1218 (0814, v1 26.0702)

