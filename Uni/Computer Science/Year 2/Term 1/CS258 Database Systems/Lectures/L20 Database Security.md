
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