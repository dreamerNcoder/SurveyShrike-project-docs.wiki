This diagram shows the internal design of the  SurveyShrike Microservice. 
The business logic and data logic related to SurveyShrike API service is written in a separate transaction processing framework. The SurveyShrike API has separate database which means all surveys are store separately.The framework receives input via Web Api and process those requests based on some simple rules. 
The SurveyShrike  data is stored up in Sqliite database.

**Note:** To reduces the RDS instance cost over AWS, I chose SQLLite database. I have followed _onion architecture _ , which means changing a data source will only impact the configuration, core application services are not aware of underlying data source.

![](https://raw.githubusercontent.com/dreamerNcoder/SurveyShrike-project-docs/master/aws.jpg)