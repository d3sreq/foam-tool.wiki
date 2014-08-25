Temporal annotations allow expressing temporal invariants among use-case steps in the whole use-case model without requiring an in-depth knowledge of the underlying temporal logic
[CTL](#ctl) (Computational Tree Logic),
[LTL](#ltl) (Linear Time Logic) or
[PLTL](#pltl) (LTL with operators related to the past).

We distinguish two types of users:
 1. **Experts in temporal logic**, who prepare templates of annotations using our TADL language.
 2. **Domain engineers**, who use a prepared set of annotations when writing use-case text.
For this activity a detailed knowledge of the temporal logic is **not necessary**.
During verification, if an error is detected, it is presented to the user in a human-readable way.

So far, we collected a number of useful annotations, but the list is not limited because new domain-specific annotations can be created using TADL templating language.
+ `#create + #use` : Useful when modeling resources that are created at one location and later used on (potentially multiple) places in the specification. 
+ `#open + #close` : Useful for modeling operations that need to be finished ones they have started.
+ `#exclude` : Useful for marking places in the specification that should NOT appear on the same execution trace. It can be used for "debugging" the specification.
+ `#init + #process + #release` : Similar to the `#open + #close` group.
However, here we have a sequence of steps between `#init` and `#process` and then steps between `#process` and `#release`, strictly in this order.

As already mentioned, such constraints are defined by an expert in temporal logic in a generic way and used in different contexts by domain experts. 

# Details for TADL developers
Below you can find details intended only for TADL developers and not for domain experts.

## TADL langauge

TADL (Temporal Annotation Definition Language) is a simple language for defining semantics of temporal annotations. These annotations come in groups, e.g. `#open + #close`. The semantics is defined as a set of temporal formulae that share variables, e.g. variables "open" and "close" in case of the `#open + #close` group.

### Annotation group: create-use
Intuitive meaning:
 1. Whenever the execution flow visits a `#create` annotation, there must be at least one branch in which the corresponding `#use` annotation is encountered.
 1. Only a single `#create` may be visited on a trace. However, multiple `#use` annotations are allowed.
 1. Finally, if `#use` is visited, there must have been a `#create` visited before.

Formally defined semantics in TADL:

	## at least one branch with "use" required after "create"
	CTL AG(create -> EF(use))

	## only one "create" is allowed
	CTL AG(create -> AX(AG(!create)))

	## if there is "use" there must have been a "create" before
	LTL G(use -> O(create))

### Annotation group: open-close
Intuitive meaning:

Formally defined semantics in TADL:

	## after "open" there must be "close"
	CTL AG(open -> AF(close))

	## no multi-open
	CTL AG(open -> AX(A[!open U close]))

	## no multi-close
	CTL AG(close -> AX(!E[!open U (close & !open)]))

	## if there is "close" there must have been a "open" before
	LTL G(close -> O(open))

### Annotation group: exclude
	## the "exclude" annotation can appear only once on a single trace
	CTL AG(exclude -> AX(AG(!exclude)))

### Annotation group: init-process-release
	# phase: init ... process
	# =======================

	## There must be "init" before "process"
	LTL  G( process -> O(init) )

	## After init, process is required on all branches
	CTL AG( init -> AF(process) )
	
	## No multi-init without process
	CTL AG( init -> AX(A[ !init U process ]) )

	# phase: process ... release
	# ==========================
	
	## There must be process before release
	LTL  G( release -> O(process) )
	
	## After process, release is required on all branches
	CTL AG( process -> AF(release) )
	
	## No multi-process without release
	CTL AG( process -> AX(A[ !process U release ]) )
	
	## No multi-release without init
	CTL AG( release -> AX( !E[ !init U (release & !init) ] ) )
## Operators in temporal formulae

Temporal formulae consist of variables, propositional logic operators and temporal operators.
Internally, all formulae are transformed into a proper representation supported by a particular model-checking back-end, in our case to NuSMV.

<a name="plogic"/> **Propositional logic operators:**
+ **¬φ** : Negation
+ **α | β** : Disjunction (OR)
+ **α & β** : Conjunction (AND)
+ **α -> β** : Implication

<a name="ctl"/> **Supported CTL operators (related to the future):**
+ **AX(φ)** : **φ** holds on all paths in the next state.  
+ **AX(φ)** : **φ** holds on all paths in the next state.  
+ **AG(φ)** : **φ** holds on all paths in all states.  
+ **AF(φ)** : On all paths there is some state in the future where **φ** holds.  
+ **A[α U β]** : On all paths, at some point **β** holds while in the meantime **α** holds.  
+ **EX(φ)** : There is a path on which **φ** holds in the next state.  
+ **EG(φ)** : There is a path on which **φ** holds globally.  
+ **EF(φ)** : There is a path with a state in the future where **φ** holds.  
+ **E[α U β]** : There is a path where at some point **β** holds while in the meantime **α** holds.  

<a name="ltl"/> **Supported LTL operators (related to the future):**
+ **X(φ)** : "Next", i.e., **φ** holds in the next state.
+ **G(φ)** : "Globally", i.e., **φ** holds in all states.
+ **F(φ)** : "Future", i.e., there is a state in the future where **φ** holds.
+ **[α U β]** : "Until", i.e., at some point **β** holds while in the meantime **α** holds.
+ **[α R β]** : "Release", is equivalent to **¬[¬α U ¬β]**. It means that **β** holds until and including the point where **α** first holds; if **α** never holds, **β** must remain holding forever.

<a name="pltl"/> **Supported PLTL operators (related to the past):**
+ **Y(φ)**: "Yesterday", i.e., **φ** holds in the previous state.
+ **H(φ)**: "Historically", i.e., **φ** holds on all states in the past.
+ **O(φ)**: "Once", i.e., **φ** holds in some state in the past.
+ **[α S β]**: "Since" is a temporal dual of **U** (Until), so that **β** holds somewhere in the past and **α** is true from then up to now.
+ **[α T β]**: "Triggered" is the temporal dual for **R** (Release), which means that **[α T β]** is equivalent to **¬[¬α S ¬β]**. In other words, **β** holds up until the present, starting from the time-step where **α** was true. If **α** never was true, then **β** must have been true always in the past.
