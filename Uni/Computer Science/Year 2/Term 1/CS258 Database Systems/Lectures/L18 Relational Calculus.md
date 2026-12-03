## Formal Language for DBs 

- SQL 
	- A 'practical' language for querying/updating tables
- Relational Algebra
	- A formal language of the RDB Model for defining 
		- Key operators on relations
		- Their properties
- Relational Calculus
	- Fundamental to defining/understanding the relational model

## Relational Algebra

Defines operations on relations, and sequences of them
- Algebraic expressions

RA is procedural
- Applies a series of operators in a specific order
- Relation(s) as input
- Relation as output

e.g.
- DEPT5_PROJS $\leftarrow P_{(Pno)}(\pi _{Pnumber}(\sigma_{Dnum=5}(PROJECT)))$
- EMP_PROJ$\leftarrow P_{Ssn,Pno}(\pi_{Essn,Pno}(WORKS\_{ON}))$
- RESULT_EMP_SSNS $\leftarrow$EMP_PROJ $\div$ DEPT5_PROJS
- RESULT $\leftarrow \pi_{Lname,Fname}(RESULT\_EMP\_SSNS\ast EMPOYEE)$

## Relational Calculus

Defines Predicates and Propositions

Predicates
- The meaning of a sentence
- Declaractive sentence - a statement

They are in effect truth value functions
- The sentence is a statement that is either True of False

Declarative statements/expressions specify
- What to retrieve
- Not how to retrieve it

## Predicates and Propositions

End users describe retrieval requests in formal or natural language
Language statements translated into predicates
- Predicates specify the 'retrieval request'
- Specifying the constraints that selected items must satisfy
But the meaning should be the same, regardless of language used

![[Pasted image 20261202153332.png]]

![[Pasted image 20261202153931.png]]

Intension of a Predicate
- The predicate's meaning
- Intension implies properties or qualities associated with the statement

Extension
- The set of all instantiations for which the predicate holds true

Could remember as:
- Intension is more intense (specific)
- Extension is more extensive (generic, wide ranging)

## Predicate Logic (First-Order Logic)

- Predicates are declarative statements about entities
- Entities
	- Can be referred to with variables
	- Variables can be instantiated
- Statements can be composed of other statements
	- Combined with logical operators (AND/OR/NOT)
- Variables can be quantified
	- Universal quantification:
		- e.g. Every student registered in course CS258
	- Existential quantification:
		- e.g. There exists a music lover that loves 'Bach'
- Giving rise to a first-order logic view


- Logical Operators: conjunction, disjunction and negation
	- Student s is on Course c AND Course c is called n
	- x is y $\lor$ x is z
	- x is $\neg$y

- Conditionals: implication, only if, if and only if
	- If it is Day w, Student s has a Lecture l
	- Student s has a Lecture l only if it is day w
	- Student s has a Lecture l if and only if it is day w

## Sets

- Let P(x) be a predicate. If a (an instance of x) is such that P(a) is true, then a satisfies P
- P(x) is the membership predicate for the set consisting of all such objects
	- y is an integer and 5 < y < 10
	- {$y \in Z$ and $y > 5$ and $y <10$}
- Usual set theory operators apply (union, disjoin, membershipo, containment, etc.)

## Relational Calculus to Relational Model

- Predicate $\approx$ Schema
	- Predicate defines Parameters for a Truth valued function
	- Schema defines attributes/domains for a valid data record
- Proposition $\approx$ Tuple
	- Proposition is a set of values for the parameters of a predicate
	- Tuple is a set of values which we hold to be true for the schema


## Relational Model

- Extension $\approx$ Relation of a Schema a.k.a relation state
	- Set of all instantiations that are true
	- Techincally, any combination of tuples from the set of cross-domain permutations (that satisfies constraints) is a valid relation
	- Current relation state is the set of tuples that represent truth valued propositions
		- These form the facts, defining truth
- Closed World Assumption
	- What is not currently known to be true (in the DB) is assumed to be False

![[Pasted image 20261202170503.png]]

## Compared to Relational Algebra

- Relational Algebra defines a standard for defining queries
	- Expressive power of query languages can be compared against it
		- Relational completeness
	- Relational Calculus turns out to offer the same expressive power
		- But RC is declarative rather than procedural

## Relational Calculus 

- Two types of RC:
	- Tuple Relational Calculus (Edgar F. Codd)
	- Domain Relational Calculus (Michel Lacroix and Alain Pirotte)
- Statements in RC are declaritive expressions, they 
	- Are True or False
	- Contain Variables that can be instantiated and quantified
	- Describe relationships among entities
	- Can be used to represent valid data records (tuples)

## Tuple Relational Calculus (TRC)

- To define queries with RC, we need to define three things:
	- The relation over which tuple variables operate 
		- The range relation
	- The condition used to select tuples (i.e. values of tuple variables) from the relation
		- The tuples making the condition true will be selected
		- Conditions are attributes referred to as 'formulas'
	- The desired (attributes) to be retrieved per each selected tuple

- (Restricted) first order logic formula over tuples
- {$t_{1}\cdot A_{1},t_{2}\cdot A_{2},\dots,t_{n}\cdot A_{n}\mid COND(t_{1},\dots,t_{n})$}
- Where COND($t_{1},\dots,t_{2}$) is a formula (shape to be defined soon)
	- with $t_{1},\dots,t_{n}$ as free variables

## TRC Basics and DB Queries

- Tuple variables range over all possible tuples
- Need to specify explicitly which relation a tuple comes from
- Atomic formulas
	- R($t_i$) where R is a relation name and $t_i$ is a tuple variable
	- ($t_i \cdot A$ <b> op</b> $t_{j}\cdot B$) with $op \in \{=,<,\leq,>,\geq,\neq\}$
	- ($t_i \cdot A$ <b> op</b> c) or ( c <b> op</b> $t_{i}\cdot A$) with $op \in \{=,<,\leq,>,\geq,\neq\}$ and c is constant
- Compound Formulas
	- NOT(F)  
	- $F_{1} \text{ OR } F_{2}$
	- $F_{1} \text{AND} F_{2}$
	- ($\forall t$) F
	- $(\exists t)F$

![[Pasted image 20261202173343.png]]

## Tuple Variables
- Conditions are either specifying 
	- The range relation
	- A selection condition (like Relational Algebra)
	- A (inner) join condition (like Relational Algebra)
- Attributes preciding '$\mid$' are essentially:
	- Equivalent to the projection Relation Algebra operator
![[Pasted image 20261202173618.png]]

## TRC comparison to SQL

![[Pasted image 20261202173641.png]]

## Quantification: Existential and Universal

$(\exists )F$ is true if and only if F is true for some t
$(\forall)F$ is true if and only if F is true for all t

- Free Variables
	- can take on any value
- Bound variables (with $\forall,\exists$)
	- fixed within scope of quantifier

![[Pasted image 20261203210023.png]]

![[Pasted image 20261203210041.png]]

![[Pasted image 20261203210142.png]]

![[Pasted image 20261203210233.png]]

![[Pasted image 20261203210242.png]]

## Quantifier Rules

![[Pasted image 20261203210352.png]]

## Quantifications

- Employees who work on some project controlled by Department 4
	- Done
- Employees who work on all projects controlled by Department 4
	- Trickier 
	- We need to digress for a bit

## Logical Implication

Need to think about implication($\implies$)
- $a\implies b$
- Antecedent $\implies$ Consequent
- Think of it as a promise, if a happens, then b will definitely happen
- For example, Heavy snow $\implies$ Business closed
- What does it mean when a is false
	- We don't know
	- If no heavy snow, the business can be closed or open
	- In fact, we don't care - imlpication still satsified (not disproved)

## Making an equivalence for implies

![[Pasted image 20261203210712.png]]

![[Pasted image 20261203210744.png]]

## Universal Quantification

![[Pasted image 20261203213025.png]]

![[Pasted image 20261203213037.png]]

![[Pasted image 20261203213045.png]]

## Full Formula

![[Pasted image 20261203213105.png]]

## More Examples

![[Pasted image 20261203213117.png]]

![[Pasted image 20261203213125.png]]

## Safety

- RC expression is safe if it's guaranteed to return a finite number of tuples
- Safety is achieved when all the values are attribute values for one of the relations explicity mentioned in the defining formula (or constants)

The expressions considered earlier are all safe

Unsafe: {t $\mid$ NOT (EMPLOYEE(T))}

<b>Fact: Safe expressions are equivalent to relational algebra</b>

## Domain Relational Calculus

- Tuple Relational Calculus: Variables range over Tuples
- Domain Relational Calculus: Variables range over Attribute Domains

$\{x_{1},\dots,x_{n} \mid COND(X_{1},\dots,x_{n})\}$

Where COND is a formula of conditions

- Only the desired attributes (to the left of $\mid$) are allowed to be free varaibles in COND
- But it may have some other (bound) variables

## DRC Basics

- Atomic Formulas
	- R($x_{1}, \dots,x_{k}$) where R is a relation name of arity k
	- Sometimes written without commas for brevity
	- ($x_{i}\text{ op }x_{j}$) with $op \in \{=.>.\leq,>,\geq,\neq \}$
	- ($t_i$ <b> op</b> c) or ( c <b> op</b> $x_{i}$) with $op \in \{=,<,\leq,>,\geq,\neq\}$ and c is constant
- Compound Formulas
	- NOT(F)  
	- $F_{1} \text{ OR } F_{2}$
	- $F_{1} \text{AND} F_{2}$
	- ($\forall x$) F
	- $(\exists x)F$
## Examples

![[Pasted image 20261203213841.png]]

![[Pasted image 20261203213848.png]]

![[Pasted image 20261203213857.png]]

![[Pasted image 20261203213906.png]]

![[Pasted image 20261203213914.png]]

## Codd's Theorem

- Codd's Theorem: Relational Algebra and Relational Calculus are equivalent in their expressive power
- Languages equivalent in expressive power to Relational Algebra are known as relationally complete
	- SQL 
	- Relational Calculus
