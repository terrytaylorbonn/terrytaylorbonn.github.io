---
layout: page
title: Understanding recent AI threats
permalink: /blog_01_new_ai_threats/
---

<br>

_Extracted by GPT from DOCX: 2026-12-07 17:45:54 EST_

<br>


This article explains whats really going on with the AI threat. I do not know for sure all the details of whats happening, but I can make some very good educated guesses (that ChatGPT agrees with). 

**TOC**

- **[Summary](#summary)**
- **[1 Humans and machines are vastly different](#1-humans-and-machines-are-vastly-different)**
- **[2 human/computer interaction before/after AI](#2-humancomputer-interaction-beforeafter-ai)**
- **[3 How AI can "see"](#3-how-ai-can-see)**
- **[4 Understanding LLM "thinking/reasoning" via an analogy with CNN "seeing"](#4-understanding-llm-thinkingreasoning-via-an-analogy-with-cnn-seeing)**
- **[5 Where LLM SI (simulated intelligence) excels ... and fails](#5-where-llm-si-simulated-intelligence-excels--and-fails)**
- **[6 The recent AI threats — why now? How to conteract?](#6-the-recent-ai-threats--why-now-how-to-conteract)**


<br>

----------------------


<br>

<a id="summary"></a>
# **Summary**

<br>

- **(1) AI is only a helpful assistant to traditional procedural (non-AI) programs (so-called "agents").**
- **(2) There always has been (for over half a century) a very organized effort to portray AI as intelligent.** AI experts all know this is not true. AI has 0 intelligence. This effort is driven by private sector desire to make money and the government sectors desire to spread propaganda.
- **(3) AI assistants are acquiring new compuational abilities that simulate some very useful capabilities of intelligent humans.** These capabilities have drastically improved the effectiveness of AI assistants (in the hands of good and bad actors).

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

<br>

<a id="11-humans-are-concious-intelligent-beings-with-emotions-senses-feelings-etc"></a>
#### **1.1 Humans are concious intelligent beings with emotions, senses, feelings, etc**

There is not such thing as a snapshot in time of what a person is thinking, feeling, seeing, etc. Human intelligence and consciousness is a symphony in time. we dont know how the human brain works, but we do know that it was a trial and error brutal evolutionary path. hte current structure simple works. achieved at great cost.

<br>

<a id="12-computers-ai-or-non-ai-are-all-clocked-binary-state-machines"></a>
#### **1.2 Computers (AI or non-AI) are all clocked binary state machines**

- after every clock cycle new data is computed.
- 100% deterministic (the same input/state always results in the same answer).
- The computer only crunches numbers. It understand nothing of the human world.
- AI = matrix math based algorithms that predict probabilities.
- In principle, AI could be performed using CPUs and even mechanical relays.

_Electro mechanical relay (**[ziptieai.com/0-demo](https://ziptieai.com/0-demo/)**)_<br><img src="/assets/blog/blog01_01.png" alt="illustration 1" width="12%" style="border: 1px solid #999;">

<br>

<a id="13-ai-is-programmed-not-trained"></a>
#### **1.3 AI is programmed, not trained**

AI:
- "training" SW compares NN output to the desired output,
- then adjusts NN algorithm parameters to make the output more accurate.
- After training the parameters are fixed.
- Thats it.

humans:
- learn about the world around them.
- not hard-coded.

Major LLMs are programmed to "misinform" about such basic facts. You often only get an honest answer if you already know the answer. a recent chat with GPT:
- ME:  you wrote "Neural network training is algorithmic parameter optimization, not necessarily the equivalent of human learning." .... THis is not even remotely similar to human learning.
- GPT: Yes. My use of "not necessarily" obscured the fundamental mechanical distinction you are making.

<br>

----------------------


<br>

<a id="2-humancomputer-interaction-beforeafter-ai"></a>
# **2 human/computer interaction before/after AI**

<br>

<a id="21-before-ai"></a>
#### **2.1 Before AI**

A Human requires a lot of intelligence to do simple arithmetic by hand.  Its a lot easier with the advent of programmable computerrs with screen and keyboard and mouse.  But there was always the problems of
- not being able to use human language for interaction.
- having to program manually all of the logic that the program had to implement.
- could not simply "train" the computer on existing material.. you had to manually extract

AI for search was great, but it still did not solve the above.

<br>

<a id="22-after-ai"></a>
#### **2.2 After AI**

Now with AI we can use human language, can train the system on example patters, and extract higher level thinking/reasoning patterns.

The perfect example is how this year I could finally interact with AI by pasting screeshots and diagrams. My favorite AI programming tool (Palantir Foundry FDE) can now "see" dialogs (a game changer). Below is an example of my typical typical interaction with FDE now (from **[ziptieai.com/pal_qs4b_deploy/](https://ziptieai.com/pal_qs4b_deploy/)**).

```
FDE:  6.17 Create the user-submitted Action
1. **.....**
2. **.....**
3. Show the webhook-selection controls.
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

- CNNs (Convoluted Neural Networks) classify images (they recognize nothing).
- CNNs are based not on "neural" networks in the sense of biological (intelligent) NNs, but rather on matrix math algorithms (as is all of AI).

<br>

<a id="31-2012-alexnet-cnn-algorithm"></a>
#### **3.1 2012 AlexNet CNN algorithm**

- See the (original ZiptieAI) diagram at (**[ziptieai.com/2.2.1b-d4-cnn-algorithm-details/](https://ziptieai.com/2.2.1b-d4-cnn-algorithm-details/)**) .
- This algorithm from 2012 was a vast improvement in image classification.

<img src="/assets/blog/blog01_03.png" alt="illustration 3" width="70%" style="border: 1px solid #999;">

<br>

<a id="32-a-very-simple-cnn"></a>
#### **3.2 A very simple CNN**

See the original ZiptieAI diagram at **[ziptieai.com/0b.2.4-concepts-convo/](https://ziptieai.com/0b.2.4-concepts-convo/)**. This is more easily understood example of CNN matrix math (for convolution, pooling, and the final "NN" output layers).

<img src="/assets/blog/blog01_04.png" alt="illustration 4" width="60%" style="border: 1px solid #999;">

<br>

<a id="33-features-in-a-cnn"></a>
#### **3.3 Features in a CNN**

A CNN basically performs matrix math to detect increasingly higher level features.

<img src="/assets/blog/blog01_05.png" alt="illustration 5" width="50%" style="border: 1px solid #999;">

- higher level features are detected from a ccombination of lower level features.
- The highest level features could be, for example, objects or faces (human, cat, dog, elephant, etc).
- Basically the CNN performs "reasoning" that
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

A newly generated LLM tranformer token is basically a classification that determines the probabilities for each of the ~50K tokens as the next token in the response.

These ZiptieAI pages analyze the CNN/LLM_TF similarities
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

<br>

<a id="51-ai-can-use-brute-force-to-detect-solutions"></a>
#### **5.1 AI can use brute force to detect solutions**

- computers are vastly faster than humans.
- an AI system can work day and night..
- it can read human UI's, docs, terminal outputs, etc.
- it has access to a massive amount of memory and running  on huge GPU NNs)
- trial and error to achieve a goal.

<br>

<a id="52-ai-breaks-encryption-algorithm-implementations-not-the-algorithm"></a>
#### **5.2 AI breaks encryption algorithm implementations (not the algorithm)**

- A mathematically secure encryption algorithm is implemented within a much larger system consisting of software, hardware, operating systems, communication protocols and human-configured settings.
- AI can assist in identifying implementation errors, insecure configurations and weaknesses in how cryptographic keys are managed, without breaking the underlying mathematical algorithm.
- AI cannot simply overcome strong cryptography by making its neural networks larger. However, we cannot rule out AI assisting in the discovery of previously unknown mathematical weaknesses.

<br>

<a id="53--ai-can-perform-learned-operations-on-relationships-between-features"></a>
#### **5.3  AI can perform learned operations on relationships between features.**

- Transformer can produce a correct conclusion that was never explicitly present in its training data.
- AI can potentially combine learned mathematical relationships in novel ways (A properly designed cryptographic algorithm deliberately eliminates the kinds of predictable relationships that AI excels at recognizing.). AI-assisted systems can also use conventional mathematical software to search for and verify new equations.

<br>

<a id="54-but-ai-can-not-come-up-with-anything-truly-original-or-intelligent"></a>
#### **5.4 But AI can not come up with anything truly original or intelligent**

Only what
- has been hard coded in an agent and
- programmed in during training.

<br>

----------------------



<br>

<a id="6-the-recent-ai-threats--why-now-how-to-conteract"></a>
# **6 The recent AI threats — why now? How to conteract?**

**With AI humans can work vastly better with computers. But thats a 2-edge sword.**

<br>

<a id="61-recent-improvements-in-ais-non-intelligent-capabilities-are-the-cause-of-the-recent-threats"></a>
#### **6.1 Recent improvements in AI's (non-intelligent) capabilities are the cause of the recent threats**

- AI  will not overcome humans with intelligence (it has none),

<br>

<a id="62-as-in-any-war-and-this-is-a-war-those-who-truly-understand-the-opponents-domestic-and-foreign-have-the-best-chance-of-winning"></a>
#### **6.2 As in any war (and this is a war), those who truly understand the opponents (domestic and foreign) have the best chance of winning.**

- Thats the guiding principle behind ZIptieAI.

<br>

----------------------


<br>

26.1207 (v1 26.1207)
