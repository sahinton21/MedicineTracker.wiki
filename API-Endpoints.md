## This is the table for the API endpoints that the web page will user

In each row is the resource that will access some row or rows in our SQL database.
In each column is the specific REST API method GET, PUT, POST, DELETE
I also will include a short description of the expected request body and response.

The endpoints will start with the roo '/' and any wildcards will be within angle brackets. 
ex) /example/\<wildcard>/level/\<variable>

|| GET | PUT | POST | DELETE |
|----|----|----|----|----|
|/user/\<name>|Used in the profile page to get the user's information. API call makes a SELECT * FROM user query. On success, a 200 status is returned along with the user profile. On failure, a 404 status is returned since the user does not exist |Not Implemented<br> Will Edit a user's profile|Not Implemented<br>Creates a new user|Illegal|
|/med/\<userid>/|Gets the medicines in the meds table associated with our user's ID. API call makes a SELECT * FROM meds query and uses the userid in the lookup. On a success, a 200 status is returned along with an array of JSON objects representing the medicines a user is taking. On a failure, a 404 status is returned since there are no medicines for the given user ID| Illegal |Creates a new medicine using a form for the name and milligram amount of the medicine. The request body requires an amount that is an integer with a value more than 0 and a name string. On success, a 200 status is returned and the medicine is successfully committed to our database. On a failure, a 400 status is returned since the user made a mistake in the input| Illegal
|/meds/\<userid>/\<medid>| Illegal |Not Implemented<be> Will be for editing a medicine|Illegal| Deletes a specific medicine by the medid wildcard. The medid is a unique primary key for the medicines in the meds table, so you should not worry about deleting some other user's medicine. This API calls a DELETE FROM meds query for our medid. On success, a 200 status is returned and the medicine is removed from the database. On a failure, a 404 status is returned since the medicine could not be found, or a 500 status is returned since the server messed up and did a delete wrong. The return value is determined by the sqlite3 query and how many rows it altered during a DELETE command.