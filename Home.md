
# Spring Social Example Project


#### Objective


*   To provide simple spring-social project
*   And Provide step by step procedure to create the project


------------------------------------------------------------

#### Introduction


##### 1.  Creating Simple Spring boot Web Application

   
*   There are number of ways to create spring boot application, here I am going with eclipse to create project 
*   Install STS(Spring Tool Suite) plugin into maven either with `MarketPlace` or `Install new software`.
*   To Install with 'Install new software' refer [here](https://spring.io/tools/sts/all "spring tool suite").
*   After Installation choose Spring Starter Project to create a project.


![starter project](https://www.quickprogrammingtips.com/wp-content/uploads/2017/02/springbootcreatingapp.jpg "spring boot project creation") 


*   As we want to create web applications add the following dependencies.
	
	*   Web
      
![Dependencies](https://static1.squarespace.com/static/54dd763ce4b01f6b05bab7db/t/58b65ad73e00be6f05adea3c/1488345818418/?format=1500w "spring boot dependencies") 


*   With is spring boot project for web application is created and be ready for coding.



##### 2. Starting with the project


*   Once spring boot project is created we can observe a main class which is annotated with @SpringBootApplication in base pacakge of the project.
*   Base package is followed with `groupid.articarftid`
*   A class which is annotated with @SpringBootApplication is same as the class which is annotated with @Configuration,@ComponentScan- for     @ComponentScan base-package name will be assigned.
*	As we added web dependencies to the project spring boot application only takes care of enabling web configuration, no need to annotate the class with @EnableWebMvc
















