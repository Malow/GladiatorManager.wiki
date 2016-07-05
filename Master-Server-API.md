Base URL: http://malow.mooo.com:7000  
Type: HTTP-JSON

### Login - POST /login   
Request-parameters  
* string email  
* string password  

Response-parameters  
* bool result  
* string authToken


### Register - POST /register
Request-parameters  
* string email  
* string username
* string password  

Response-parameters  
* bool result  
* string authToken


### SendPasswordResetToken- POST /sendpwresettoken
Request-parameters  
* string email  

Response-parameters  
* bool result  


### ResetPassword - POST /resetpw
Request-parameters  
* string email  
* string password  
* string pwResetToken  

Response-parameters  
* bool result  
* string authToken


### GetCharacters - POST /getcharacters
Request-parameters  
* string email  
* string authToken

Response-parameters  
* bool result  
* Character[] characters  

Example: {"characters":[{"id":1,"name":"test test","level":2,"xp":19,"age":25,"strength":16,"dexterity":16,"constitution":14,"intelligence":6,"willpower":11},{"id":2,"name":"test2 test2","level":3,"xp":32,"age":31,"strength":10,"dexterity":9,"constitution":12,"intelligence":17,"willpower":10}],"result":true}