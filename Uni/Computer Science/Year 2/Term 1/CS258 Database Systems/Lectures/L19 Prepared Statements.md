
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

Parameters can't be executed as code
- Query plan ahs already been compiled
- No need to remove keywords or escape characters
	- And less complex, error prone
- Therefore immune to SQL injection attacks

Query is parsed/compiled once then executed multiple times
- For larger numbers of execute and more complex queries, this can be considerable performance advantage

![[Pasted image 20261217234946.png]]

## More Mitigations

Only provide applications / users with the necessary permissions
- We'll talk about GRANTing access later in the module

Keep the schema secret so people can't guess table/column names
- Don't rely on this alone - it's Security by Obscurity!
- Attackers send thousands of guesses, they might guess it anyway
- Doesn't help with projects that publish the schema for good reason
	- e.g Open Source projects

Keep errors vague - not techincally detailed
- Don't tell the user that's an invalid value for the 'username' column
	- Because now they know there's a username column
- Sort of similar obscurity as above
	- But usually better not to describe too many errors

## Funny 

![[Pasted image 20261218235454.png]]