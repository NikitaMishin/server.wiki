# Api 

  `auth/register/`   
Тип : `POST`  
Пример запроса :

    {"username": "nikita",  
    "password": "secret"}
Media type: application/json  
  
Возвращаемое значение : 
 `HTTP 201 Created` or `HTTP 400 Bad Request` with
 
`{
    "username": [  
        "This field may not be blank."  
    ],  
    "password": [  
        "This field may not be blank."  
    ]  
 }`


***
 `auth/auth-jwt/`  

API View that receives a POST with a user's username and password.
Returns a JSON Web Token that can be used for authenticated requests.


Return :
 `{
    "token": "sometoken"
}` or 
`{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}`


***
 `auth/auth-jwt-refresh/`  


API View that returns a refreshed token (with new expiration) based on existing token

***
`serverpath/auth/auth-by-access-token/vk-oauth2/?access_token=token`  

Pass vk token to authorize and register

***
 `auth/auth-jwt-verify` 

API View that checks the veracity of a token, returning the token if it is valid.


 