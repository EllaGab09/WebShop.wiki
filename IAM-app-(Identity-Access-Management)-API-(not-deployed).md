
# IAM Api EndPoints:


## Summary: There are 8 endpoints during dev.

1: getToken60s

2: getToken7Days

3: Login

4: Register user

5: Remove user

6: Get all users

7: get detailed user

8: Update user


## Notes:

Note 1: Roles/claims will be imbedded into the token, they can be read by IAM or WebShop. If FrontEnd need Roles they are sent as a IEnumerable<sträng>

Note 2: Logout is tricky with token. Logout is optional and not included below.

Note 3: There are 5 possible roles, where each user can have one or many roles. ("User", "Admin", "Root", "Spare1", "Spare2").

Note 4: Admin can change things in WebShop, ie orders. root can change users in IAM.

Note 5: Users can not change their own password, only root can change users at the moment.

Note 6: If the body has data or a token is in the header, we have to use the POST verb, ie all of below is POST.

Note 7: Username is always the email, ie username and email will always be identical in the EF-Identity db.

---------------------

## 1:
/api/Values/getToken60s

POST

{

	"email": "test@test.com",

	 "password": "test" 

}

Returns: 

{

    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6InRlc3RAdGVzdC5jb20iLCJuYmYiOjE2MjY0MjE0NDgsImV4cCI6MTYyNjQyMTUwOCwiaWF0IjoxNjI2NDIxNDQ4fQ.6-gayc10nUIZsNLhGLCqfHYQwjjDKqr2WMO52ZmHVT4"

}

STATUS 200 OK

This token is valid for 60 seconds.

------------------------
## 2:

/api/Values/getToken7Days

POST

{ 

	"email": "dev@dev.com",
	 "password": "dev"

}

Returns: 

{

    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6ImRldkBkZXYuY29tIiwibmJmIjoxNjI2NDI1ODAzLCJleHAiOjE2MjcwMzA2MDMsImlhdCI6MTYyNjQyNTgwM30.7pkym68wkiiEFFnMhi7r4iyRF5xNlusJib49rsApBso"

}

STATUS 200 OK

This token is valid for 7 Days.

------------------------

## 3:

/api/Access/login

POST

{

         "email": "string",		//Must be correct Email
	 "password": "string"		//No requirements to start with

}

//Success

Returns: 

{

    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6ImRldkBkZXYuY29tIiwibmJmIjoxNjI2NDI1ODAzLCJleHAiOjE2MjcwMzA2MDMsImlhdCI6MTYyNjQyNTgwM30.7pkym68wkiiEFFnMhi7r4iyRF5xNlusJib49rsApBso"

}
STATUS 200 OK

//If fail

Returns:

STATUS 401 Unauthorized //Incorrect user(email) or pass.

------------------------

## 4:

/api/UserManagement/RegisterUser

POST

{

         "email": "string",		//Must be correct Email
	 "password": "string"		//No requirements to start with

}

//Success

Returns: 

STATUS 200 OK

//If fail

Returns:

STATUS 409 Conflict //User already exists.

------------------------

## 5:

/api/UserManagement/RemoveUser

[Header must contain token with "root" Role]

POST

{

         "email": "string",		//Must be correct Email
	 "password": "string"		//No requirements to start with

}

//Success

Returns: 

{

	 "email": "string",		//Mirror POST data, for future usage	
	 "password": "string"		//Mirror POST data, for future usage

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User not found.

------------------------

## 6:

/api/UserManagement/GetAllUsers

[Header must contain token with "root" Role]

POST

{

}

//Success

Returns: 

{

	//List of users, ie username and roles for each user. To many kids around, ill update this one later :)

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User list is Empty

------------------------

## 7:

/api/UserManagement/GetUserDetails

[Header must contain token with "root" Role]

POST

{

	"email":"string"

}

//Success

Returns: 

{

	"email":"string",
	"password": "string,
	"roles":["User", "Admin"] 	//could be more roles

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User not found

------------------------

## 8:

/api/UserManagement/UpdateUser

[Header must contain token with "Root" Role]

POST

{

	"email":"string",
	"password": "string,
	"roles":["User", "Admin", "Root"] 	//could be any mix of roles.

}

//Success

Returns: 

{

}

STATUS 200 OK

//If fail

Returns:

STATUS 400 Bad Request //User not found, or faulty data

------------------------
