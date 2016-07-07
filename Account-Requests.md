* **Login - POST /login**
 + Request-parameters
   + string email
    + string password  
`{"email":"test@test.com","password":"test"}`
 + Response-parameters
   + bool result
    + string authToken  
`{"result":true,"authToken":"IUUIG709g709h8ui"}`

-

* **Register - POST /register**
 + Request-parameters
   + string email
    + string username  
    + string password  
`{"email":"test@test.com","username":"test","password":"test"}`
 + Response-parameters
   + bool result
    + string authToken  
`{"result":true,"authToken":"IUUIG709g709h8ui"}`

-

* **SendPasswordResetToken - POST /sendpwresettoken**
 + Request-parameters
   + string email  
`{"email":"test@test.com"}`
 + Response-parameters
   + bool result  
`{"result":true}`

-

* **ResetPassword - POST /resetpw**
 + Request-parameters
   + string email
    + string password  
    + string pwResetToken  
`{"email":"test@test.com","password":"test","pwResetToken":"GQEWIUUIG709g709h8ui"}`
 + Response-parameters
   + bool result
    + string authToken  
`{"result":true,"authToken":"IUUIG709g709h8ui"}`

-

* **SetTeamName - POST /setteamname**
 + Request-parameters
   + string email
    + string authToken
    + string teamName  
`{"email":"test@test.com","authToken":"IUUIG709g709h8ui","teamName":"Team Awesome"}`
 + Response-parameters
   + bool result
`{"result":true}`

-