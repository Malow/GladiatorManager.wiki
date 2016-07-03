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