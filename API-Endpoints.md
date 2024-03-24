## This is the table for the API endpoints that the web page will user

In each row is the resource that will access some row or rows in our SQL database.
In each column is the specific REST API method GET, PUT, POST, DELETE
I also will include a short description of the expected request body and response.

The endpoints will start with the roo '/' and any wildcards will be within angle brackets. 
ex) /example/\<wildcard>/level/\<variable>

|| GET | PUT | POST | DELETE |
|----|----|----|----|----|
|/user/\<name>|Used in the profile page to get the user's information. On success, a 200 status is returned along with the user profile. On failure, a 404 status is returned since the user does not exist |Not Implemented<br> Will Edit a user's profile|Not Implemented<br>Creates a new user|Illegal|

|/med/\<userid>/|Gets the medicines in the meds table associated with our user's ID. |||