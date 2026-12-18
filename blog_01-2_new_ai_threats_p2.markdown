---
layout: page
title: Understanding AI threats Part 2 -- Diffie Hellman (DH) key exchange example (WIP)
permalink: /blog_01-2_new_ai_threats_p2/
---

[← Blog](/blog/) 

<br>

This article (very draft) is part 2 in the ZAI series about the most likely causes of the recent avanlache of AI threats. 


**[blog_01_CHATS](/blog_01_CHATS/)**


**TOC**

- **[Summary: The real threat of AI "breaking" things. Its not intelligence... its automation.](#summary)**
- **[Chat with GPT about DH](#dh-chat)**. NOTE that my thoughts about the DH were incomplete... and how GPT told me about the "Chinese remainder theorem"... imagine how much GPT shortens my time to research something.. just a hint aobut how fast AI enables LLMs to brute-force test at unimagineable speeds! 



<br>

----------------------


<br>

<a id="summary"></a>

# **Summary: The real threat of AI "breaking" things. Its not intelligence... its automation.**

<br>

The idea is the following (I need to write this out later)

1. The latest LLMs have improved "reasoning" and "Thinking" ("RT"). These are marketing terms for the workflows extracted from massive amounts of text, including math texts.
1. RT allows you to give an LLM a problem, and the LLM can search from its vast "library" of workflows.
1. LLM then can do brute-force trial and error on the selected workflows.

Example: DH (see GPT discussion below) 
1. DH is a method for 2 sides (A and B, Alice and Bob) to exchange 3 public numbers, and computer from those a shared secret. 
1. Others who intercept the numbers can't (its practically impossible) compute the shared secret. 
1. It's not really that complicated of an algorithm.

How DH was developed: 
1. TINKERING AND DISCOVERY: Humans (math pros) probably stumbled upon this idea when they were tinkering and saw something interesting.
1. PERFECTING THE IMPLEMENTATION ALGORITHM: It took a long time for humans to perfect. Creating SW to test, asking hackers to try to break it, etc. 

AI can work on such things a gazillion times faster than humans. 
1. Now you could just give an LLM 
   - A long list of computational algorithms
   - Ask to try various modifications... brute force trial and error.
1. And the let the LLM run for days, week, months.

That requires:
1. A lot of power. 
1. A lot of a AI chips. 

What they discover might not be how to break the original algorithm, but rather discover a
1. Weakness in the original algorithm implementation.
1. Discover another math "needle in haystack" algorithm that can be used to break the original. 


Thats why
1. The AI race.
1. Non-friendly countries wants high performance chips.
1. Nvidia knew this when they were selling their chips to non-friendly countries.

<br>

#### **This is the real threat of AI "breaking" things. Its not intelligence... its automation.**


<br>



#### **PS1: Amodei (the Time Man of the Year! wow!) also realizes this.**

The threat has nothing to do with intelligence... AI has absolutely no intelligence. It has to do with deduction and speed. If you want to stop that, then go back to the stone age. What Amodei and his backers want: A government enforced monopoly. More of a threat than Mr. and Mrs. Huang's shenanigans.

Its interesting that is such questions about security, usually people want open source... but Amodei wants the opposite. That should tell you something about his real goals.


<br>



#### **PS2: The real problem, the race:**

Creating your AI-generated shield before your adversary creates an AI spear (and you discovering the AI spear before the enemy does).


<br>


#### **PS3: Shopify CEO makes a very very interesting comparison with the bootleggers who were pushing prohibition.**

https://www.zerohedge.com/ai/shopify-ceo-warns-powerful-ai-doom-cult-sabotaging-efforts-make-ai-safer 



<br>

----------------------
----------------------
----------------------
----------------------
----------------------
----------------------
----------------------

<br>

<a id="dh-chat"></a>


# **DIFFIE HELLMAN CHAT**

<br>


# **ME1: describe process for generating a common secret without exchanging that secret**

<br> 

### FDE: This is called Diffie–Hellman key exchange (DH). 

It allows two parties to independently calculate the same shared secret over a public communications channel without ever transmitting the secret itself.
1. Basic mathematical principle
The process exploits modular exponentiation:

<img src="/assets/sun-69.png" alt="xxxx" width="36%" style="border: 1px solid #999;">


<br>

----------------------

<br>

# ME2: **what happens if  p is not prime?**

<br>


### FDE **The mathematics still works if&#x20;**\\(p\\)**&#x20;is not prime, but the security can be significantly weakened.**

The fundamental identity remains true for any positive integer \\(p\\):


<img src="/assets/sun-70.png" alt="xxxx" width="36%" style="border: 1px solid #999;">



Alice and Bob will still calculate the same shared secret.

## **Why use a prime number?**

Consider the powers of \\(g=5\\) using two different moduli:

| Exponent \\(x\\) | \\(5^x\bmod 23\\) (prime) | \\(5^x\bmod 24\\) (composite) |
| ---------------- | ------------------------- | ----------------------------- |
| 1                | 5                         | 5                             |
| 2                | 2                         | 1                             |
| 3                | 10                        | 5                             |
| 4                | 4                         | 1                             |
| 5                | 20                        | 5                             |
| 6                | 8                         | 1                             |
| 7                | 17                        | 5                             |
| 8                | 16                        | 1                             |
| 9                | 11                        | 5                             |
| 10               | 9                         | 1                             |

With \\(p=24\\), the results simply alternate between 5 and 1. There are only two possible shared secrets, regardless of how large the private exponents are.

With \\(p=23\\), the sequence generates 22 distinct nonzero values before repeating.

## **Why this matters**

When \\(p\\) is prime:

- Every nonzero value has a multiplicative inverse.
- The nonzero values form a cyclic multiplicative group.
- A suitable generator \\(g\\) can produce all \\(p-1\\) nonzero values.

When \\(p\\) is composite:

- The sequence may repeat very quickly.
- Some values may not have multiplicative inverses.
- Factoring \\(p\\) may allow an attacker to break the problem into smaller, easier mathematical problems.

However, **being prime is necessary for standard finite-field Diffie–Hellman, but is not sufficient for security.** The generator and the order of the group it generates must also be carefully selected.

The objective is not merely to have enormous numbers. It is to create an enormous space of possible secrets in which reversing the modular exponentiation is computationally difficult.


<br>

----------------------

<br>

# **ME3: i thought about it.. and i think the main reason for the prime number is that if its not, then the resulting mod result will be the sum of the mod results for the 2 factors.**


<br>

You are very close to an important mathematical reason for using a prime modulus. The principle you are thinking of is called the **Chinese Remainder Theorem (CRT)**.

The only correction is that the result is not a simple sum of the two modular results. It is a **weighted sum, followed by another modulo operation**.

Suppose:

```
p=35=5\times7
```


Instead of calculating

```
x=3^{13}\bmod35
```


we can perform two independent, smaller calculations:

```
r_1=3^{13}\bmod5=3
```


```
r_2=3^{13}\bmod7=3
```


Then reconstruct the original result:

```
x=(21r_1+15r_2)\bmod35

x=(63+45)\bmod35=3
```


The coefficients 21 and 15 are chosen based on the two factors.



## **Why this matters for Diffie–Hellman**

<img src="/assets/sun-71.png" alt="xxxx" width="36%" style="border: 1px solid #999;">




If the modulus consists of known, relatively prime factors, an attacker can decompose one large discrete logarithm problem into smaller problems.

If the modulus is prime, this particular decomposition is impossible.

There is, however, a second consideration: even when (p) is prime, the multiplicative group has order (p-1). If (p-1) consists entirely of small prime factors, an attacker can exploit those factors using the **Pohlig–Hellman algorithm**.

This is why cryptographers frequently use a *safe prime*:

```
[ p=2q+1 ]
```

where both (p) and (q) are prime.

**Your underlying insight is correct:** factorization can allow a large modular arithmetic problem to be decomposed into smaller, computationally easier problems. Using a carefully selected prime modulus prevents that particular weakness.



<br>

----------------------

<br>


26.1213 (v1 26.1213)
