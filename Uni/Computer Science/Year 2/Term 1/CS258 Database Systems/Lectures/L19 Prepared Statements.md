
## An Insecure Approach

Can we change the following to print more than one animal?

![[Pasted image 20261217233947.png]]

Can we change this to show the contents of the login table?

![[Pasted image 20261217234017.png]]

Can we change this to change the password of 'root' in the login table?

![[Pasted image 20261217234223.png]]

Can we change this to delete  the contents of the login tables?

![[Pasted image 20261217234247.png]]
## SQL Injection

- Attacker injects a string that changes the SQL command
- It can cause
	- Unauthorised data manipulation / retrieval
	- Execute harmful system commands
		- e.g. Deny service to the app 
		- Drop tables, revoke access to other users
- SQL Manipulation most common:
	- Change a SQL command in the app 
	- Add conditions in WHERE
	- Expand query using union, intersect, minus
- Can also inject code to actually change data

## Some Mitigations

Only allow known good data
- For example
	- If you're expecting an integer input, remove non-numeric characters
	- Removing special characters from input strings
	- Removing SQL keywords from input strings
- OK, but possibly rather limiting
Escaping all data
- For example. replace all ' characters with \\' so they are kept within the string
- Lots of other things to escape (e.g.semicolon, quotes, slashes)
In both above cases, use a library, don't make it yourself
- Risk of forgetting to escape/ remove something

## Prepared Statements
![[Pasted image 20261217234615.png]]

The prepareStatement method can operate without the data
- Parses the query
- Compiles a query plan
The actual value of the data doesn't affect the query plan
- DBMS just needs to know that there will be some data when it's executed
- DBMS already knows how query should be executed
DBMS has seperation between:
- Executable part of the real query
- The parameter that shouldn't be interpreted as code

## Advantages of Prep Statements

