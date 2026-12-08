---
layout: page
title: Understanding recent AI threats (WIP 26.1208)
permalink: /blog_01_new_ai_threats/
---

<br>

This article explains the ZiptieAI take on the most likely causes of the recent avanlache of AI threats. ChatGPT agrees with most of the core arguments.


**[blog_01_CHATS](/blog_01_CHATS/)**


**TOC**

- **[Summary](#summary)**
- **[1 Humans and machines are vastly different](#1-humans-and-machines-are-vastly-different)**
- **[2 Human/computer interaction before/after AI](#2-humancomputer-interaction-beforeafter-ai)**
- **[3 How AI can "see"](#3-how-ai-can-see)**
- **[4 Understanding LLM "thinking/reasoning" via an analogy with CNN "seeing"](#4-understanding-llm-thinkingreasoning-via-an-analogy-with-cnn-seeing)**
- **[5 Where LLM SI (simulated intelligence) excels and fails](#5-where-llm-si-simulated-intelligence-excels--and-fails)**
- **[6 The recent AI threats — why now? How to counteract?](#6-the-recent-ai-threats--why-now-how-to-conteract)**


<br>

----------------------


<br>

<a id="summary"></a>

# **Summary**

<br>

- **(1) AI is only a helpful assistant to traditional procedural (non-AI) programs (so-called "agents").**
- **(2) There always has been (for over half a century) a very organized effort to portray AI as intelligent.** AI has 0 intelligence. 
- **(3) AI assistants are acquiring very powerful computational capabilities that simulate aspects of human intelligence.** These capabilities have drastically improved the effectiveness of AI assistants (in the hands of good and bad actors).



_**This diagram (created by GPT) has some very basic errors** (see comments below)_<img src="/assets/blog/blog01_11.png" alt="illustration 1" width="100%" style="border: 1px solid #999;">

After GPT created the above diagram, we had the following short chat about the errors in the above diagram. **The reasons AI makes such errors has to do with how LLMs perform reasoning (see section 5.1)**. I have to manually redo most AI-generated diagrams (in Excalidraw for example) and then ask GPT to verify my work. 

<img src="/assets/blog/blog01_12.png" alt="illustration 1" width="80%" style="border: 1px solid #999;">


<br>

<!-- 
#### **(4) An example of AI propaganda (encountered while working on this article)**
ME: You wrote that AI is acquiring human capabilities. they are not. tehy are acquiring capabilities that simulate human vision, understanding, etc.,, but these are matrix math based probability computation, ..

GPT: Agreed. ... There is a fundamental distinction between acquiring human capabilities and acquiring computational capabilities that simulate human abilities.

<br> -->

----------------------



<br>

<a id="1-humans-and-machines-are-vastly-different"></a>

# **1 Humans and machines are vastly different**

To understand what is happening, you first have to understand the differences between human intelligence and binary machines.  

<br>

<a id="11-humans-are-concious-intelligent-beings-with-emotions-senses-feelings-etc"></a>

#### **1.1 Humans are conscious intelligent beings**

There is no such thing as a snapshot in time of what a person is thinking, feeling, or seeing. Human intelligence and consciousness is a symphony in time. We dont know how the human brain works, but we do know that it was developed over a long period of brutal evolution (the vast majority of gene mutations resulted in death). The current brain structure that hosts intelligence was achieved at great cost.

<br>

<a id="12-computers-ai-or-non-ai-are-all-clocked-binary-state-machines"></a>

#### **1.2 Computers (AI or non-AI) are all clocked binary state machines**

Compared to the human brain, AI computers are stone age tools:
- After every clock cycle new data is computed.
- Computations are 100% deterministic (the same input/state always results in the same output).
- AI computers crunch numbers. They have no thinking, no feelings, no emotions, no sight (those who created AI are quite aware of this). The name "attention" (for the algorithmic breakthrough that is a key part of the basis of modern LLM transformers) is a misleading marketing term. A proper term would be "context computation". 
- All of AI is pure computation. Matrix math based algorithms that compute probabilities. 
- These algorithms were achieved by trial and error. 
- In principle, AI could be run on CPUs and even mechanical relays.<br>_Electro mechanical relay (**[ziptieai.com/0-demo](https://ziptieai.com/0-demo/)**)_<br><img src="/assets/blog/blog01_01.png" alt="illustration 1" width="12%" style="border: 1px solid #999;">

<br>

<a id="13-ai-is-programmed-not-trained"></a>

#### **1.3 AI is programmed (not "trained")**

Humans learn about the world around them.

AI learns nothing. AI is programmed by "training" SW that
- Compares NN input text to the desired output text.
- Adjusts NN computational parameters to make the output more accurate.

Thats it. After training the parameters are fixed. No learning. In fact, there is no neural network at all. That marketing term was inspired by the diagrams used to represent matrix math algorithms that are the foundation of AI.

Everything programmed into AI comes from training data. An LLM's world view is totally controlled by who selects the training data. But even if you get a misleading answer from AI, if you ask the right questions you can often coax AI to stating the facts. An example from my chats with GPT while writing this article:
- ME: You wrote "Neural network training is algorithmic parameter optimization, not necessarily the equivalent of human learning." NN training is not even remotely similar to human learning.
- GPT: Yes. My use of "not necessarily" obscured the fundamental mechanical distinction you are making.

"Obscured". :)

<br>

----------------------

<br>

<a id="2-humancomputer-interaction-beforeafter-ai"></a>

# **2 Human/computer interaction before/after AI**

<br>

<a id="21-before-ai"></a>

#### **2.1 Before AI (LLMs)**

A human requires a lot of intelligence (and training) to do simple arithmetic by hand (I still remember how long it took me to master the multiplication cards all the way up to 12*12=144). Slide rules great enhanced human computational capabilities. But programmable computers with monitors, keyboards and mice changed the human world. But (before practical AI) a lot of inconveniences still remained:
- Not being able to use human language for interaction with computers.
- Having to manually program all of the logic in a computer program (higher level languages and compilers lessened that burden greatly).
- Could not simply "train" the computer on existing (textual) material.

AI for search was great, but it still did not solve most of the above problems. 

<br>

<a id="22-after-ai"></a>

#### **2.2 After AI**

Now with LLM AI we can use human language, train the system on example text, and extract higher level thinking/reasoning patterns.

The perfect example of this is how this year I could finally interact with AI by pasting screenshots and diagrams. My favorite AI programming tool (Palantir Foundry FDE) can now "see" dialogs (a game changer). Below is an example of my typical typical interaction with FDE nowadays (from **[ziptieai.com/pal_qs4b_deploy/](https://ziptieai.com/pal_qs4b_deploy/)**).

```
FDE:  6.17 Create the user-submitted Action
1. ........
2. Show the webhook-selection controls.
ME:
```
<img src="/assets/blog/blog01_02.png" alt="illustration 2" width="70%" style="border: 1px solid #999;">
```
FDE: 6.18 Choose Writeback—not Side Effect .........
```

<br>

----------------------


<br>

<a id="3-how-ai-can-see"></a>

# **3 How AI can "see"**

That new capability I talked about in 2.2 above was made possible by the invention of CNNs (Convoluted Neural Networks) than can classify images. Note however that CNNs
- See nothing, recognize nothing.
- Are based not on true NNs, but rather on matrix math algorithms (as is all of AI).

<br>

<a id="31-2012-alexnet-cnn-algorithm"></a>

#### **3.1 2012 AlexNet CNN algorithm**

The following (original ZiptieAI) diagram shows a simplified version of the the 2012 AlexNet CNN. AlexNet was a vast improvement in image classification.

_ZiptieAI depiction of AlexNet (see **[ziptieai.com/2.2.1b-d4-cnn-algorithm-details/](https://ziptieai.com/2.2.1b-d4-cnn-algorithm-details/)**)_

<img src="/assets/blog/blog01_03.png" alt="illustration 3" width="70%" style="border: 1px solid #999;">

<br>

<a id="32-a-very-simple-cnn"></a>

#### **3.2 A very simple CNN**

This (ZiptieAI original) example is a much simpler example of CNN matrix math (for convolution, pooling, and the final "NN" output layers).
 

_Simplified CNN diagram (see **[ziptieai.com/0b.2.4-concepts-convo/](https://ziptieai.com/0b.2.4-concepts-convo/)**)_.<img src="/assets/blog/blog01_04.png" alt="illustration 4" width="60%" style="border: 1px solid #999;">

<br>

<a id="33-features-in-a-cnn"></a>

#### **3.3 Features in a CNN**

A CNN basically performs matrix math to detect increasingly higher level features.
- higher level features are detected from a ccombination of lower level features.
- The highest level features could be, for example, objects or faces (human, cat, dog, elephant, etc).

<img src="/assets/blog/blog01_05.png" alt="illustration 5" width="50%" style="border: 1px solid #999;">


Basically the CNN performs "reasoning" that
  - certain combinations of certain types of lower levle features
  - indicate certain types of higher level features.<br><img src="/assets/blog/blog01_06.png" alt="illustration 6" width="60%" style="border: 1px solid #999;">

<br>

----------------------



<br>

<a id="4-understanding-llm-thinkingreasoning-via-an-analogy-with-cnn-seeing"></a>

# **4 Understanding LLM "thinking/reasoning" via an analogy with CNN "seeing"**

<br>

<a id="41-llm-inference-is-analogous-to-cnn-seeing--zai-pages"></a>

#### **4.1 LLM inference is analogous to CNN seeing  (ZAI pages)**

A newly generated LLM tranformer token is basically a classification that determines the probabilities for each of the ~50K tokens as the next token in the response. These ZiptieAI pages analyze the CNN/LLM_TF similarities
- **[ziptieai.com/0-demo/](https://ziptieai.com/0-demo/)**
- **[ziptieai.com/2.2b-cnn-tf-comparison/](https://ziptieai.com/2.2b-cnn-tf-comparison/)**
- **[github.com/terrytaylorbonn/auxdrone/wiki/Core-AI-concepts#4-llm-transformer-tf](https://github.com/terrytaylorbonn/auxdrone/wiki/Core-AI-concepts#4-llm-transformer-tf)**
- **[ziptieai.com/2.0-ufas/](https://ziptieai.com/2.0-ufas/)**

<br>

<a id="42-llm-thoughtreasoning-is-analogous-to-high-level-cnn-hierarchical-vision-features"></a>

#### **4.2 LLM "thought/reasoning" is analogous to high level CNN hierarchical vision features**

GPT: I agree with the basic premise ... (learned operations) that there is a relationship between hierarchical visual feature detection in CNNs and hierarchical semantic feature processing in Transformers.

<table>
<tr><th>CNN</th><th>Transformer</th></tr>
<tr><td>Pixel information</td><td>Token information</td></tr>
<tr><td>Low-level visual features</td><td>Low-level semantic features</td></tr>
<tr><td>Combinations of visual features</td><td>Combinations of semantic features</td></tr>
<tr><td>Spatial relationships</td><td>Semantic and logical relationships</td></tr>
<tr><td>Object classification</td><td>Reasoning and prediction</td></tr>
</table>

<br>

----------------------



<br>

<a id="5-where-llm-si-simulated-intelligence-excels--and-fails"></a>

# **5 Where LLM SI (simulated intelligence) excels ... and fails**

**AI is a multifaceted miracle of computational engineerging.** The "thinking/reasoning" engine alone (discussed above in 4.2) is perhaps the most important capability of SI.

<br>

<a id="53--ai-can-perform-learned-operations-on-relationships-between-features"></a>

#### **5.1  AI can perform learned operations on relationships between features ("thinking/reasoning")**

_**[Original chat](/blog_01_CHATS2/)**_

During training, the Transformer parameters are optimized using enormous amounts of material containing examples of:
- Instructions and corresponding responses.
- Questions and answers.
- Logical reasoning and problem-solving.

When the LLM receives a prompt, the Transformer performs numerical computations that can activate and combine relevant learned patterns. This supports what is perhaps the core capability of the current level of AI algorithms: "Thinking/reasoning".  

The significance of this is that the LLM can simultaneously satisfy two very different requirements:
- Interpret complex information and perform simulated reasoning.
- Express the results in a format that conventional software can reliably process.

The first provides flexibility. The second enables automation.
- Without the second capability, much of the first capability would still require a human intermediary.

Transformers can also "extrapolate" such learned patterns.
- Transformer can produce a correct conclusion that was never explicitly present in its training data.
- AI can potentially combine learned mathematical relationships in novel ways (A properly designed cryptographic algorithm deliberately eliminates the kinds of predictable relationships that AI excels at recognizing.). AI-assisted systems can also use conventional mathematical software to search for and verify new equations.

<img src="/assets/blog/blog01_13.png" alt="illustration 1" width="80%" style="border: 1px solid #999;">


<br>

<a id="51-ai-can-use-brute-force-to-detect-solutions"></a>

#### **5.2 AI can use brute force to detect solutions**

Perhaps AI's greatest strength is the ability to rapidly "evolve" in sheer power and speed. Especially the evolution of the HW that allows massive levels of AI brute-force computation. AI is probably mostly used to help computers automatically perform brute-force searches for the best answers. And this requires the ability to gracefully excecute the processing of human language:
- computers are vastly faster than humans.
- an AI system can work day and night..
- it can read human UI's, docs, terminal outputs, etc.
- it has access to a massive amount of memory and running  on huge GPU NNs)
- trial and error to achieve a goal.

<br>

<a id="52-ai-breaks-encryption-algorithm-implementations-not-the-algorithm"></a>

#### **5.3 AI breaks encryption algorithm implementations (not the algorithm)**

AI can analyze the massive complexity of the huge amount of code that forms the basis of modern computers (these computers are stone age tools compared to human intelligence, but they excel at crude (but critical) binary tasks that humans can not possible handle)
- A mathematically secure encryption algorithm is implemented within a much larger system consisting of software, hardware, operating systems, communication protocols and human-configured settings.
- AI can assist in identifying implementation errors, insecure configurations and weaknesses in how cryptographic keys are managed, without breaking the underlying mathematical algorithm.
- AI cannot simply overcome strong cryptography by making its neural networks larger. However, we cannot rule out AI assisting in the discovery of previously unknown mathematical weaknesses.

<br>

<a id="54-but-ai-can-not-come-up-with-anything-truly-original-or-intelligent"></a>

#### **5.4 But AI can not come up with anything truly original or intelligent**

Only what
- has been hard coded in an agent and
- programmed in during training.

Humans invented AI. AI invents nothing. 

<br>

----------------------



<br>

<a id="6-the-recent-ai-threats--why-now-how-to-conteract"></a>

# **6 The recent AI threats — why now? How to counteract?**

**With AI humans can work vastly better with computers. But thats a 2-edge sword.**

<br>

<a id="61-recent-improvements-in-ais-non-intelligent-capabilities-are-the-cause-of-the-recent-threats"></a>

#### **6.1 Recent improvements in AI's (non-intelligent) capabilities are the cause of the recent threats**

The second edge of that sword is 
- Computers can also process vastly better the human interface aspect of computer systems. 
- Without human assistance. 
- And do this at speeds billions or trillions of times faster than humans possibly could. 24/7.
- AI does not need genuine intelligence (AI has none) to overcome humans. 
- AI simply overcomes human-designed computer systems (until humans have mastered the art of using AI to designed and protect safe computer systems). 

<br>

<a id="62-as-in-any-war-and-this-is-a-war-those-who-truly-understand-the-opponents-domestic-and-foreign-have-the-best-chance-of-winning"></a>

#### **6.2 As in any war (and this is a war), those who truly understand the opponents (domestic and foreign) have the best chance of winning**

- Thats the guiding principle behind ZIptieAI.

<br>


----------------------


<br>


26.1208 (v1 26.1207)
