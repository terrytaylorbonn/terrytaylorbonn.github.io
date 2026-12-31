---
layout: page
title: The main challenges to learning Foundry -- An example
permalink: /2_ei_TOC_learn_challenges/
---

[← Learning Foundry (the ZiptieAI approach)](/3_ei_TOC/) (_26.1231 v01_)

<br>

#### **Search for ME3, ME4, ME13, ME14**

I spent hours trying to figure out the 
- Dialog below about "restrictive views"
- Terminology used 
- FDE instructions and explanations. 

It all needs a total redesign, with new docs and better terminology. Frustrating.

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



(an hour of chats about this.... finally..... )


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

#### ME3

```
so the toc for this is something liek this.
this was an absolutely chaotic demo because of the UI and terms.

2.8.4 — Restricted views	32
2.8.4.0 OVERVIEW	32
2.8.4.1 Modify dataset contents (upload file)	35
2.8.4.2 BULLET 1: Specify input Dataset	38
2.8.4.3 BULLET 2: Specify column values that will hide a row ("granular policy" editor):	39
2.8.4.4 BULLET 3: Optionally remove markings ("inherited" from the "granular" policy) "	43
2.8.4.5 CREATE THE RESTRICTED VIEW	49
2.8.4.6 PREVIEW the restricted view	52
2.8.4.7 TEST: REMOVE MARKING (the source is blocked while the restricted view remains readable)	54
2.8.4.8 request access to dataset (SEE ROW_ALLOWED ONLY)	57
2.8.4.9 Restore your lab membership markings	59
2.8.4.10 SUMMARY	61
```


**Yes—this structure follows your three core decisions, then creation, testing, and restoration.**

Three wording corrections matter:
- **2.8.4.4:** the marking requirement is inherited from the **source dataset**, not from the row-filter rule.
- **2.8.4.7:** remove **your membership in the marking**, not the marking from the source.
- **2.8.4.8:** **ROW_ALLOWED only** is what the **restricted view** shows—not what requesting access to the original dataset produces.

Here is the corrected version, keeping your numbering:

```text
2.8.4 — Restricted views
2.8.4.0 OVERVIEW
2.8.4.1 Modify dataset contents (upload file)
2.8.4.2 BULLET 1: Specify the input dataset
2.8.4.3 BULLET 2: Specify the view’s row filter (“granular policy”)
2.8.4.4 BULLET 3: Optionally remove the view’s inherited source-marking requirement
2.8.4.5 CREATE THE RESTRICTED VIEW
2.8.4.6 PREVIEW the restricted view
2.8.4.7 Temporarily remove your marking membership—keep the source marked
2.8.4.8 TEST: source blocked; restricted view shows ROW_ALLOWED only
2.8.4.9 Restore your marking membership
2.8.4.10 SUMMARY
```

**The decisive test is .8:** the person cannot read the complete original but can read the permitted row through the view. That is the behavior this demo is intended to establish.


<br>

------------------

<br>

#### ME4

```
pic 1
This UI design is total chaos.

The following description sums things up:

there are 3 situations depending on values of

M = membership (of a marking)
R = row restriction policy (with the unfortunate terminology = "granular" policy)
1 (xM xR)
everything shown

ROW T
ROW F

2 M (xR)
everything shown or nothing shown.
this is a "restricted" view (you see nothing) or everything.

you are a member of M
ROW T
ROW F

you are not a member of M
xxxx
xxxx

3 (xM) R
This is a filtered view or partial view.
You only see the filtered rows specified by row restriction ("granular") policy.

row filter (row restrictions ("granular") policy) shows only T rows
ROW T
xxxxx
```

<img src="/assets/sun-83.png" alt="drones" width="80%" style="border: 1px solid #999;">


**Yes—these are two independent restrictions.** For clarity, use:
- **M:** marking membership is **required**.
- **R:** a row filter is **applied**.

Your three cases are correct, assuming the person satisfies the other role/organization requirements.

**There is also a fourth combination:**

### 4. M + R — both restrictions apply

**Person has the required marking membership:**
```text
ROW T
xxxxx
```

**Person lacks that membership:**
```text
Access denied
```

Membership lets the person pass the marking gate; it does **not** remove the view’s row filter.

### Your current screenshot

- **Original dataset:** your **case 2**—marking required, no row filter.
- **Restricted view:** currently **case 4**—it still inherits the marking requirement **and** has the row filter.

For our planned demonstration, **Stop Inheriting** changes the view from **case 4 to case 3**. The original dataset remains **case 2**.

**That is the intended contrast: protected complete source versus an accessible, row-filtered view.** “Access denied” here means the data cannot be read through that route—not that its rows were removed.

<br>

------------------

<br>

#### ME5

my combo 2 already covers your combo 4


Your combo 2 covers the marking gate’s all-or-nothing behavior—yes.

The distinction is that you labelled it M (xR):

Passing M with no row filter → both rows.
Passing M with the row filter active → T row only.
Failing M → access denied in either case.
We do not need another main concept. Keep your explanation and add:

The marking requirement can also apply to a filtered view. Passing it permits access only to the rows that the view’s row rule allows.

<br>

------------------

<br>

#### ME6

the parantheses were meant to say that R does not matter.... i should have made that clearer.

NOTE: the term "granular" suggests a table cell, not a table row.
a row is not a grain... its a row of grains, of atomic values.


**Understood—I read your parentheses as “R is absent”; you meant “set R aside when explaining the marking check.”** That resolves the disagreement.

Your separation is:

- **M:** does the person pass the marking gate?
- **R:** which rows may be returned once access is permitted?

On **“granular”**: it does not technically specify a cell-sized unit; it means finer-grained than some larger unit. Here, that unit is the whole dataset, and the restriction operates **row by row**.

But **“row-selection rule” or “row filter” is much clearer for this example**. We can use that wording throughout your guide, mentioning **“granular policy”** only to identify the corresponding UI control.


<br>

------------------

<br>

#### ME7


"granular" is not rows.  
a row is not a grain. 
this is a terminology error, and a big one.
its very misleading.

about combo 2:
this is a "restricted" view (you see nothing) or everything.
that means that the truly restrictive view depends on M, not R.
R is not granular, it is not restrictive, it is a filtered view.


**“Marking-gated access” versus “row-filtered view” is a clear distinction for your guide.** But I should not blur one important security point:

**A server-enforced row filter is also a restriction.** It is different from a display filter that the viewer can simply clear.

In our intended setup:

- **M on the source:** the person cannot open the complete original dataset.
- **R on the view:** the person can read `ROW_ALLOWED`, but cannot retrieve `ROW_BLOCKED` **through that view**—even though the view no longer requires M.

So:

> **M controls whether the person can use that access route.  
> R controls which data that route returns.**

Neither is “more truly” restrictive; they restrict different things. Together they make our example work.

Regarding **granular**, the technical word does not exclusively mean cell-level—it can mean finer than whole-dataset access. Therefore I would not call row-level usage a terminology error. **I do agree that “row-selection rule” explains this screen much more directly.**

We can consistently use **“marking requirement”** and **“row filter”** in your notes, while retaining the fact that **both are enforced access restrictions**, not merely presentation choices.



<br>

------------------

<br>

#### ME8

granular restrictions are normally called "filters"


For the column-value condition in this demo, yes—“row filter” is the clearest description.

Use:

Set the restricted view’s row filter
Foundry UI label: “Compose a granular policy”

The only qualification worth retaining is that this filter is enforced on reads through the view; an ordinary viewer cannot clear it to reveal the excluded rows.

I’ll use row filter from here.

<br>

------------------

<br>

#### ME9

no, you dont have to use that term.
my frustration is not with you,
but with the quality of the UI design and terminology.
i am wasting 2 days on this.


**Understood. You’re spending time reverse-engineering the interface, not learning an inherently complicated operation.** Two days is a substantial cost for something whose core you summarized in three bullets.

The generic row-policy description and the poorly distinguished source/view marking requirements made the mechanism harder to see. Debating whether those labels are technically defensible does not solve that usability problem.

I won’t keep defending or replacing the terminology. **My job here is to explain what each control actually does, what it changes, and why it is needed—before asking you to click it.** We can leave the terminology discussion there.

<br>

------------------

<br>

#### ME10

you gave me a working demo. thats your job. well done.


Thank you. A working demo, verified outcomes, and a clear record of what remains untested—that’s the standard I’ll keep aiming for.


<br>

------------------

<br>


#### ME11

<img src="/assets/sun-84.png" alt="drones" width="80%" style="border: 1px solid #999;">

**The picture shows two configurations of the same source/view pair—not four separate resources.**

### Symbols

- **ABC badge on a dataset/view:** ABC membership is required.
- **ABC badge beside a person:** that person has the membership.
- **Green eye:** can read through that route.
- **Grey crossed-out eye:** cannot read through that route.

The picture assumes other role and organization requirements are satisfied.

## LEFT: both source and view require ABC

**Top person—no ABC membership:**
- Cannot read the original.
- Cannot read the view.

**Bottom person—has ABC membership:**
- Can read **all rows through the original**.
- Can read **the permitted rows through the view**.

**The warning:** someone who can read the view may also be able to open the complete original. The view’s filter does not restrict that separate source-access route.

## RIGHT: the view stops inheriting ABC

The original **keeps ABC**. The view **no longer requires ABC**, but **keeps its row filter**.

**Top person—no ABC membership:**
- Still cannot read the original.
- **Can now read the permitted rows through the view.**

**Bottom person—has ABC membership:**
- Can still read the complete original.
- Can also use the filtered view.

## The purpose

**Let someone read a permitted subset without giving them access to the complete original.**

In our example, the top person on the right can read **ROW_ALLOWED through the view**, but cannot open the source to retrieve **ROW_BLOCKED**.

**No marking is removed from the original, and no source rows are changed.**


<br>

------------------

<br>

#### ME12

<img src="/assets/sun-85.png" alt="drones" width="80%" style="border: 1px solid #999;">

**The upper-right “Access requirements” means marking requirements attached to the restricted-view resource itself.**

In your screenshot:

- **Access requirements → No markings required:** the view itself adds no marking requirement.
- **Data access requirements → Exam2_RequiresMembership:** reading its data still requires the marking inherited from the source.

**Both sections apply.** The upper “None” does not cancel the lower requirement.

A clearer heading for that upper box would be:

> **Markings required by the view itself**

Roles and organization access still apply separately. With the configuration shown, someone lacking **Exam2_RequiresMembership** still cannot read the view’s data.

<br>

------------------

<br>

#### ME13

so does it change anthing where hte marking came from?

**For reading the view’s rows: no.** If the same marking is required, the person must satisfy it regardless of where it came from.

**The origin matters when managing the requirement:**

- **On the view itself:** it is a requirement attached to that view.
- **Inherited from the source:** you can stop requiring it **through this view** while leaving the original dataset protected.

If the same marking appears in **both** right-hand sections, stopping inheritance alone would not remove the view’s other requirement.

**So the UI is separating the origin and management of the requirements—not two different kinds of marking membership.** For the row-read decision, either place can require the same membership.


<br>

------------------

<br>

#### ME14

so our demo should have inherited and restricted-view marking examples.

**Yes. Showing both would make the reason for those two UI sections concrete.** Our existing procedure mainly covered inherited markings and stopping inheritance—not adding a marking to the view itself.

Use the **same source, row filter, and existing marking**, with three clearly labelled configurations:

1. **Inherited marking only**
   - View’s own marking: none.
   - Inherited source marking: required.
   - Shows where the inherited requirement appears.

2. **View’s own marking only**
   - Add the marking to the view itself.
   - Stop inheriting that marking from the source.
   - The source keeps its protection.
   - Shows the independently configured view requirement.

3. **No marking required by the view**
   - Neither a view-owned nor inherited marking requirement.
   - Row filter remains.
   - This is our original demonstration: source blocked, permitted row readable through the view.

**Configurations 1 and 2 should give the same row-read result when they require the same marking.** What differs is where that requirement is configured and managed.

We should keep the view-owned-marking example separate so it does not accidentally invalidate the original no-membership test, and restore membership after testing. No need for another dataset or marking.


<br>

------------------

<br>




