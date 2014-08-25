# Main concepts

## Flow Annotations

## Temporal Annotations

Temporal annotations allow expressing temporal invariants among use-case steps in the whole use-case model without requiring an in-depth knowledge of the underlying temporal logic
[CTL](#ctl) (Computational Tree Logic),
[LTL](#ltl) (Linear Time Logic) or
[PLTL](#pltl) (LTL with operators related to the past).

## Temporal operators

<a name="ctl"/> **Supported [CTL] operators (related to the future):**
+ **AX(φ)** : **φ** holds on all paths in the next state.  
+ **AX(φ)** : **φ** holds on all paths in the next state.  
+ **AG(φ)** : **φ** holds on all paths in all states.  
+ **AF(φ)** : On all paths there is some state in the future where **φ** holds.  
+ **A[α U β]** : On all paths, at some point **β** holds while in the meantime **α** holds.  
+ **EX(φ)** : There is a path on which **φ** holds in the next state.  
+ **EG(φ)** : There is a path on which **φ** holds globally.  
+ **EF(φ)** : There is a path with a state in the future where **φ** holds.  
+ **E[α U β]** : There is a path where at some point **β** holds while in the meantime **α** holds.  

**Supported LTL operators (related to the future):**
+ **X(φ)** : "Next", i.e., **φ** holds in the next state.
+ **G(φ)** : "Globally", i.e., **φ** holds in all states.
+ **F(φ)** : "Future", i.e., there is a state in the future where **φ** holds.
+ **[α U β]** : "Until", i.e., at some point **β** holds while in the meantime **α** holds.
+ **[α R β]** : "Release", is equivalent to **¬[¬α U ¬β]**. It means that **β** holds until and including the point where **α** first holds; if **α** never holds, **β** must remain holding forever.

<PLTL>**Supported PLTL operators (related to the past):**
+ **Y(φ)**: "Yesterday", i.e., **φ** holds in the previous state.
+ **H(φ)**: "Historically", i.e., **φ** holds on all states in the past.
+ **O(φ)**: "Once", i.e., **φ** holds in some state in the past.
+ **[α S β]**: "Since" is a temporal dual of **U** (Until), so that **β** holds somewhere in the past and **α** is true from then up to now.
+ **[α T β]**: "Triggered" is the temporal dual for **R** (Release), which means that **[α T β]** is equivalent to **¬[¬α S ¬β]**. In other words, **β** holds up until the present, starting from the time-step where **α** was true. If **α** never was true, then **β** must have been true always in the past.

## TADL templates
LTL logic
## Input format

# Verification overview
[[img/MethodDetailSimple.png]]

## From use-cases to LTS

## From LTS to NuSMV