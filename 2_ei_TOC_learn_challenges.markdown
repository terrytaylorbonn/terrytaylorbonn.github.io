---
layout: page
title: The main challenges to learning Foundry -- An example
permalink: /2_ei_TOC_learn_challenges/
---

[← Learning Foundry (the ZiptieAI approach)](/3_ei_TOC/) (_26.1231 v01_)

<br>

I spent hours trying to figure out the 
- Dialog below about "restrictive views"
- Terminology used 
- FDE instructions and explanations. 

<br>

In the end i wrote the following 3 bullets that summarizes what it does. 
- specify input dataset (contains marking restrictions (type1)) for the restricted view
- specify new ("granular") restrictions (type 2): do not show dataset rows with specified specific column values.     
- optionally delete specified marking restrictions (type 1) in the restricted view

<br>

Thats it. It only took 3 bullets. And I could vastly simplify the dialogs involved. 

This is the main challlenge of learning Foundry. That is why you need to spend time on ZAI low-level quick starts. I spent months doing MID-LEVEL Foundry tutorials, and was still lost in the all the dialogs and many of the terms. 

<br>

_In docx [#678\_pal\_foundry\_3a\_exam\_app-dev\_P1-CDE\_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) search for "CRAZY_RESTRICTED_VIEW_DIALOG CHATS" (section 2.8.4.0b)._<img src="/assets/sun-82.png" alt="drones" width="80%" style="border: 1px solid #999;">

<br>

------------------

<br>


#### ME1: So this is the process
- specify input dataset (contains marking restrictions (type1)) for the restricted view
- specify new ("granular") restrictions (type 2): do not show dataset rows with specified specific column values.     
- optionally delete specified marking restrictions (type 1) in the restricted view

Users still need the appropriate role and organization access to the view. Removing that marking requirement does not make the view public.

#### FDE: Yes—that is a clear description of this demo. Your labels distinguish the two controls:

Type 1 — marking requirement: which readers satisfy the required membership.
Type 2 — row-selection rule: which rows those readers receive through the view.
Removing an inherited Type 1 requirement from the view does not remove its Type 2 rule, change the source dataset’s protection, or delete the marking itself.

Your final sentence about roles, organization access, and not making the view public is correct.

<br>

------------------

<br>


#### ME2: sorry, i described in 3 bullet point the core of what is being done.
This is why i have to write my own docs and own qs's.

#### FDE2: No apology needed. Your three bullets are the core explanation I should have given at the start. 
I made you reconstruct the mechanism from UI labels and repeated qualifications.

That is precisely the value of your docs and QSs: state the simple mechanism first, then map the dialogs onto it—not make the reader infer the mechanism from the dialogs.

**I’ll use your three-bullet explanation as the baseline for this example. Additional details should sit underneath it only when they are needed.**

<br>

------------------

<br>





