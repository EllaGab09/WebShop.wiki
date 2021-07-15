PRELIMINARY 

* I think we can have auth as a separate app/service
* Im having some deployment problems with iam-app, below is work in progress. 
* Roles will be included in the token in the next version.
* Postman config file will be posted in teams.



---------------------------
Endpoint 1:
GET
https://webshop-iam-01.azurewebsites.net/api/Values/getToken60s
Body
{
  "email": "test@test.com",
  "password": "test"
}

Reply with a token that is valid for 60 seconds
---------------------------
Endpoint 2:
GET
https://webshop-iam-01.azurewebsites.net/api/Values/getToken7Days
Body
{
  "email": "dev@dev.com",
  "password": "dev"
}

Reply with a token that is valid for 7 days
---------------------------





