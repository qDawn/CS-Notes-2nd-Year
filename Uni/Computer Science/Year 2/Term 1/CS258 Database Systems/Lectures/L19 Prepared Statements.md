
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

