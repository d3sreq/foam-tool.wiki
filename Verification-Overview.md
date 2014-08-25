# Main concepts

## Flow Annotations

Execution of a use-case starts with the first step of its main scenario and then continues till the end, possibly, visiting optional branches.
The execution can be further altered by:
+ **aborts** which prematurely end the scenario -- typically as a reaction to an error;
+ **includes** which incorporate (inline) another use-case in the place of a particular step,
+ **jumps** (gotos) which move execution to a specified use-case step, and 
+ **conditions** (guards) of extensions and variations.
In textual use-cases, everything is expressed in natural language.
In FOAM, using so-called **flow-annotations**, we can make such information machine-readable.

`#(abort)`  
This flow annotation expresses an abort of the scenario.
An abort causes the execution of a use-case to be terminated at the step where the annotation appears.
However, if the use-case has been included into another use-case, only the included use-case is terminated and the execution returns to the parent use-case at the step immediately following the including step.

`#(goto:s)`  
This annotation represents a jump within the same use-case.
The parameter `s` indicates the target step of the jump.
It should be noted that after finishing a variation/extension, the default behavior is to continue in its parent scenario.
It is strongly advised to restrict jumps to the parent scenario, even though in general, FOAM does not impose any restriction on jumps within a single use-case.

`#(include:u)`  
This annotation specifies an inclusion (inlining) of another use-case `u`.

`#(mark:b_i)`  
We assume the existence of globally accessible boolean variables `b_1, .., b_n` initialized to `false`.
The `#(mark:b_i)` annotation sets `b_i` to `true` when visited.

`#(guard: f(b_1, ..., b_k) )`  
The `f` parameter of this annotation is a propositional logic formula over the boolean variables
`b_1, ..., b_k`.
The annotation serves as a guard for extensions and variations.
That is, a variation/extension can be followed only if the formula `f` is true.


## Temporal Annotations

Temporal annotations allow expressing temporal invariants among use-case steps in the whole use-case model without requiring an in-depth knowledge of the underlying temporal logic
[CTL](#ctl) (Computational Tree Logic),
[LTL](#ltl) (Linear Time Logic) or
[PLTL](#pltl) (LTL with operators related to the past).

FOAM allows these annotation to be user-defined.
In particular, it distinguishes two types of users:
 1. **experts in temporal logic** who prepare templates of annotations using our TADL language
 2. **domain engineers** who refer to the names of these templates when associating use-case steps with annotations. For this activity a detailed knowledge of the temporal logic is **not necessary**.

 temporal constraint expressed by a formula is also written down in a human-readable form for error reporting which is useful for showing a counter-example to the user.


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

## TADL templates

### Annotation group: create-use
	## at least one branch with "use" required after "create"
	CTL AG(create -> EF(use))

	## only one "create" is allowed
	CTL AG(create -> AX(AG(!create)))

	## if there is "use" there must have been a "create" before
	LTL G(use -> O(create))

### Annotation group: open-close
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


## Input format

# Verification overview
[[img/MethodDetailSimple.png]]

## From use-cases to LTS

## From LTS to NuSMV