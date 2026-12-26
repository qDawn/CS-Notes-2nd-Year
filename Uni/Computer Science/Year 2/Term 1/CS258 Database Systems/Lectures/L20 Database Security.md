
## Database Security Concepts

- Systems e.g. Where to handle security (Hardware/Software/Database)
- Law (Definitions of Legal/Ethical conduct)
- Ethics
- Politics
- Society

## Threats to Databases

- Confidentialilty 
	- Protect against unauthorised disclosure
- Integrity
	- Protect against unauthorised change or data corruption
- Availability
	- Protect right ot data access (e.g. stop 'denial of service')

(CIA Triad from CS140)


## Protection Mechanisms

Access Control 
- Who and How (what can individuals do with their access)
Inference Control
- Provide access to statistics about the data but not actual data
Flow Control
- Prevent data being read from a protected area
- then written into an unprotected area
Encryption 
- Encrupt in DB and only allow certain entities the key
- How could it be searched?
- Data encrypted 'at rest' or just 'in transit'

## Database Security : DBA

- DBMS has Database Security and Authorisation Subsystem
- Two types of DB Security Mechanisms:
	- Discretionary
		- Grant/Revoke Access Priveleges
	- Mandatory
		- Enforce classification levels for users and data items
- Database Administrator
	- In charge of DB management including security
		- Account Creation
		- Privelege Granting(Discretionaray)
		- Privelege Revocation(Discretionary)
		- Security Level Assignment (Mandatory)

## Security Reviews

System Logs
- Logs entry for each operation applied to the database
- Used to recover from transaction failure or system crash
- Used for security purposes as an audit trail

Database Audit
- Performed after suspicious activities detected
- Review the log
	- Consider all accesses and operations applied during a certain period


## Discretionary Access Control

Can use query language to GRANT and REVOKE priveleges

Types of priveleges:
- Account level
	- Priveleges that account has (commands they can run)
		- CREATE SCHEMA 
		- CREATE TABLE
		-  CREATE VIEW
		- DROP
		- ALTER
		- SELECT
		- UPDATE
- Relation level
	- Access to each individual relation or view
	- e.g some accounts might have SELECT permissions
	- other might have SELECT/INSERT/UPDATE/DELETE


## Relation Level (and Views Level)

Follows the access matrix model
- rows(subjects)
- columns(objects)
- M(i,j) represents the types of priveleges that subject i holds on object j

![[Pasted image 20261221183405.png]]

## Privelege Control

- Each relation is assigned an owner account
- Usually the account that created the relation
- Owner of a relation is given all priveleges on that relation

<b> SQL </b>
- Can assign an owner to whole schema
	- Colleciton of tables/views/procedures, etc.
	- Can have multiple schemas within a database
		- (a bit like a namespace/subfolder)
- Owner can pass priveleges on any of the relations to other users
- CREATE SCHEMA example AUTHORIZATION jonny

## Granting SQL Priveleges

- Retrieval
	- SELECT
- Modification
	- INSERT
	- UPDATE
	- DELETE
- Referencing
	- REFERENCES

```  postgresql
GRANT SELECT ON table_name TO username
GRANT UPDATE ON table_name TO username
```
## Views for DAC

- Views also useful for DAC
	- Suppose we want someone to only have access to some attributes of table1
	- Rather than granting SELECT on table1, create a VIEW of those attributes
	- Then grant SELECT on the VIEW
- Grating priveleges on views similar to granting priveleges on tables

``` PostgreSQL
CREATE VIEW species_name_marine AS
SELECT scientificname, commonname FROM
species_details WHERE habitat = 'marine'
GRANT SELECT on species_names_marine TO website
```

## Revocation and Propagation of Priveleges 

- Sometimes priveleges granted temporarily 
- So we cancel/revoke them with REVOKE

- GRANT OPTION allows to grant(propogate) same priveleges to others
- So priveleges may be granted without knowledge of owner 
- If a privelege revoked, also revoked for the propagations based on it

- U1 grants privilege to U2 and U2 grants privilege to U3 and U1 revokes it
	- Then U3 will also lose the privilege
- What if U3 had received the same privilege also from another U4?
	- Then U3 would keep the privelege

### Example
![[Pasted image 20261222194843.png]]![[Pasted image 20261222194858.png]]

## Propagation Limit

- Some DBMSs allow users to impose horizontqal and vertical limits on propagation
	- Not supported by SQL
- Horizontal Limit
	- an account given GRANT OPTION can grant the privilege to at most i other accounts
- Vertical Limit
	- An account given a privilege with vertical propagation limit of j can only grant the privilege with a vertical limit smaller than j
	- Vertical limit of 0 equivalent to having no GRANT OPTION

### Example

![[Pasted image 20261223030737.png]]

## Mandatory Access Control

- Discretionary Access Control is all or nothing
- More fine grained classification often required
	- Data and users classified into security classes
- Most commercial DBMSs only use Discretionary Access Control
- DBMS vendors have special version of their RDBMS for 
	- Government, Military, Corporate
	- Typical Classification
		- Top Secret (TS) $\geq$ Secret (S) $\geq$ Classified (C) $\geq$ Unclassified(U)
- Mandatory AC can be combined with Discretionary AC

## Bell-LaPadula Model

Top Secret (TS) $\geq$ Secret (S) $\geq$ Classified (C) $\geq$ Unclassified(U)

- Apply a securit level (TS,S,C,U) to each
	- subject(user, account, program) - class (S)   also called 'clearance' of S
	- object(relation, tuple, column, view, operation) - class(O)
- These restrictions also enforced:
	- Simple Security: S is not allowed to read O unless:
		- class(S) $\geq$ class(O) 
		- "no read up"
	- Confinement: S is not allowed to write O unless:
		- class(O) $\geq$ class(S)
		- "No write down"

## Multi-Level Security

- To incorporate multi-level security into the relational DB model
	- Assign security classifications to attributes
- But also have a 'Tuple Classification' (TC)
- TC = highest of all attribute classifications within the tuple
- Multi-level relation schema
	- $R(A_{1},C_{1},\dots,A_{n},C_{n},TC)$
- Multiple tuples can exist at different classifications
	- 'Apparent key' - attributes that would form the key in a regular relation
		- The real key incorporates the tuple's classification
	- Multiple tupels with the same apparent key: 'Polyinstantiation'

![[Pasted image 20261225214234.png]]

![[Pasted image 20261225214247.png]]
![[Pasted image 20261225214310.png]]
![[Pasted image 20261225214319.png]]

### What would happen if a user with clearance U tried to add a tuple for BC?

- Can't refuse to add it - would give away the existence of BC at a higher level
	- Spoiling confidentiality
- Can't replace the BC tuple - would mean a U user could overwrite data
	- Spoiling integrity
- So we need to add it anyway - hence Polyinstantiation

### Extra notes

- Filtering adds extra NULL values where classification is higher than clearance
- All attributes from the apparent key must be non-NULL and must have the same security classification within the individual tuple
- All other attributes must have greater or identical classification
	- So a user can see the key if they are permitted to see any of the tuple

## MAC vs DAC

- DAC more flexible, so more suitable in many domains
- DAC vulnerable to attacks, such as embedded Trojan horses
- DAC has no mechanism to control how information used once it has been accessed by authorised users
- MAC prevents illegal flows of information
- MAC rigid, requires security classification
- In most situations,DAC gives a better trade-off between security and applicability
- But, for application areas where info control is paramount (e.g. military,government) MAC is a necessity

## Role-Based Access Control (RBAC)

- Roles represent groups of users, assigned to a role
- Used in large-scale enterprises as well as web applications
	- Can be used with MAC or DAC
- Roles can be created and destroyed
	- CREATE ROLE... and DESTROY ROLE ..
- Privileges are given to roles or revoked from them
	- GRANT SELECT ON T1 TO Role1
- Roles can be arranged in a hierarchy
	- GRANT ROLE role1 TO jonny
	- GRANT ROLE employee TO manager
		- Now managers inherit all the permisssions of employees

## Statistical Databases

- Statistical/ Aggregated data about populations (subgroups)
	- Preventing direct access to confidential data about individuals
- How is this achieved?
	- Prohibit queries that retrieve individual rows
	- Only statistical aggregate functions allowed
		- Averages, sums, counts, maxima, etc.
	- Queries only concern populations
	- Population is a set of tuples that satisfy some condition
		- e.g. City = 'Coventry' AND Occupation = 'Lecturer'

## Inference

- But, series of statistical queries may reveal values of individuals 
	- Inference attack
- Particularly if we can identify a small population
	- Via a COUNT query with a suitable condition
	- SELECT COUNT (*) FROM PERSON WHERE \<condition\> 
	- SELECT AVG(income) FROM PERSON WHERE \<condition\>
- If I want to find salary of someone I know
	- Live in a small village(city field)
	- Have an unusualy occupation
	- Keep adding conditions until I get a count of 1
	- Then request the average of those with that condition
## Inference control

- What can we do about inference attacks?
	- Establish a threshold on population size
	- Prohibit repeated queries aobut the same population
	- Partition records into larger groups
		- Allow queries on complete groups or sets of groups
			- But not their subsets
	- Introduce inaccuracies(noise) into the results
		- e.g. randomised response..

## Randomised Response

- Idea: Insert noise to ensure plausible deniability
- When collecting/ recording sensitive data
	- Something with a binary value
		- Did person 'cheat'? Have a disease?
	- Still need to know true population of 'cheaters'
- For each tuple before recording true value, flip a coin
	- If heads, record Truth
	- If tails, record YES
- Analysis:
	- 50% will get TAILS, so 50% of YES is useless
	- If p is the percentage of NO, overall correct NO percentagae is 2p

## Flow control

- A flow between X and Y happens when a program reads from X and writes into Y
- Flow policies
	- Regulate distribution/flow of information among accessible objects
	- Specify the channels along which information is allowed to move
- Crude Binary Classification
	- Two classes of information: confidential (C) and non-confidential (N)
	- Allow all flows except from C to N
- Assign security class to each program/ memory region
	- Program reads a memory segment
		- Only if the program's security class is as high as that of the segment
	- Program writes toa memory segment
		- Only if the porgram's class is as low as that of the segment

## Explicit vs Implicit Flow 

- Explicit
	- Direct assignments
	- $l = h \mod 2;$
- Implicit
	- Involve conditionals
	- $h = h \mod 2$
	- $l=0$
	- $if (h==1) \text{ then } l =1$ 
- In both cases, we end up with $l=h\mod 2$ 
- If $h=1$, then memory access control could pick up $l=1$ as illegal

## Oracle Label-Based Security

- Oracle Label-Based Security
	- Allows row-level access control
	- Users and data have labels representing access control policies
	- Policies executed every time a table/view is queried
	- Developers can build applications using label-based access control
- Virtual Private Databases (VPD)
	- Each DB Object is bound to a security policy
	- Security policies are procedures stored in the database
	- Execution of a policy adds a predicate (WHERE clause) to the user's SQL statement, thus modifying the user's data access
		- This is transparent to the user
- Label contains information about the security level
	- optionally about compartments (e.g. FIN,CHEM)
	- and groups (e.g. WR,WR_SAL)
		- can form a hierarchy (WR includes WR_SAL)
			- WR
				- WR_SAL

![[Pasted image 20261226213227.png]]

![[Pasted image 20261226213235.png]]

![[Pasted image 20261226213242.png]]