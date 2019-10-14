JWT Token based authentication is implementated to secure the WebApi services. Identity Microservice acts as a Auth server and issues a valid token after validating the user credentitals. The API Gateway sends the token to the client. The client app uses the token for the subsequent request.

![](https://raw.githubusercontent.com/dreamerNcoder/SurveyShrike-project-docs/master/jwt.jpg)