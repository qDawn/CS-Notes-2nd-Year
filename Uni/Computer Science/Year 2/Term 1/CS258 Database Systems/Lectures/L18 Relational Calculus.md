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

