
This is v0.1 of the IAM API.

* The goal is to have a separate application for identification.
* This application is deployed, and have two endpoints at the moment.
* A Postman config file will be posted in teams with 4 calls, ie how to acquire a token, and how to use the token in the WebShop app



---------------------------
Endpoint 1:
POST
https://iam20210715143921.azurewebsites.net/api/Values/getToken60s
Body
{
  "email": "test@test.com",
  "password": "test"
}

Reply is a token that is valid for 60 seconds
---------------------------
Endpoint 2:
POST
https://iam20210715143921.azurewebsites.net/api/Values/getToken7Days
Body
{
  "email": "dev@dev.com",
  "password": "dev"
}

Reply is a token that is valid for 7 days
---------------------------





