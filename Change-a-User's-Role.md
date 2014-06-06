# How to Change a User's Role in the DB #

1. First, lookup the user's id in the `User_` table:

	```
	SELECT * FROM User_ WHERE emailAddress LIKE "%thurner@mit.edu%";
	```

	Remember the value of the `userId` column (in my case `1452568`)

2. Lookup the id of the new role the user should get in the `Role_` table. In my case, `10118` for Administrator. 

3. Modify the user -> role mapping in the table `Users_Roles`, use the appropriate `userId` and `roleId` from above steps:
	
	```
	UPDATE Users_Roles SET roleId = "10118" WHERE userId = "1452568" LIMIT 1;
	```
