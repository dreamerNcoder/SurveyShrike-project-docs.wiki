The SurveyShrike application is build based on the microservices architecture. There are serveral advantages in building a application using Microservices architecture like Services can be developed, deployed and scaled independently.
The below diagram shows the high level design of Back-end architecture.

**Identity Microservice -** Authenticates user based on username, password and issues a JWT Bearer token which contains Claims-based identity information in it.

**SurveyShrike API Microservice -** Handles survey related operations operations

**SurveyShrike UI - ** The ui has been build with Angular 8 with bootstrap style framework. The UI is capable of getting deployed as a service. 

![](https://raw.githubusercontent.com/dreamerNcoder/SurveyShrike-project-docs/master/arch.jpg)


***