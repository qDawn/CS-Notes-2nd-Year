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

