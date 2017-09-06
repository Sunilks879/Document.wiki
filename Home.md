# Document
Contains important documents for reference

## Important Links
- [Pivotal-Cloud-Foundry-Knowledge-Base](https://discuss.pivotal.io/hc/en-us/categories/200072648-Pivotal-Cloud-Foundry-Knowledge-Base)
- [Spring dependency management](https://gist.github.com/tygern/7ae839d0165e7f2bd141402654dc8966)
- [spring-cloud-services](https://docs.pivotal.io/spring-cloud-services/common/client-dependencies.html)
- [platform-acceleration-lab](https://platform-acceleration-lab-links-v1.cfapps.io/)
- [cloud.rohitkelapure.com](http://cloud.rohitkelapure.com/2016/10/snap-analysis-of-applications.html)
- [debugging-the-buildpack](https://github.com/cloudfoundry/java-buildpack/blob/master/docs/debugging-the-buildpack.md)
- [ephemerol](https://github.com/Pivotal-Field-Engineering/ephemerol)
- [Practical Microservices](https://docs.google.com/document/d/1WU7pKwW-Sx5Wrc0pQoM7r4vrSanXa2VcrQ1F6siCwvY/edit#heading=h.xvv6bc2hme7d)
- [microservices.io](http://microservices.io/index.html)
- [Value-Objects](https://www.infoq.com/presentations/Value-Objects-Dan-Bergh-Johnsson)
- [event-driven-data-management-microservices](https://www.nginx.com/blog/event-driven-data-management-microservices/)
- [cognizant-pal-v1.cfapps.io](https://cognizant-pal-v1.cfapps.io)
- [microservices-monoliths-noops](http://blog.arungupta.me/microservices-monoliths-noops/)
- [design-patterns-for-microservices](https://azure.microsoft.com/en-in/blog/design-patterns-for-microservices/)
- [Patterns](https://docs.microsoft.com/en-us/azure/architecture/patterns/)
- [Spring MVC](https://www.javatpoint.com/spring-3-mvc-tutorial)
- [Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation](http://www.synchronit.com/downloads/Continuous%20Delivery%20-%20Reliable%20Software%20Releases%20Through%20Build,%20Test%20And%20Deployment%20Automation.pdf)
- [Migrating to Cloud Native Application Architectures](https://download3.vmware.com/vmworld/2015/downloads/oreilly-cloud-native-archx.pdf)
- [Java Re-Defined](http://www.java-redefined.com/2013/08/java-collections-internal-working.html)
- [Journal Dev](http://www.journaldev.com/2888/spring-tutorial-spring-core-tutorial)
- [How todo In Java](http://howtodoinjava.com/)
- [httpstatuscodes](http://www.restapitutorial.com/httpstatuscodes.html)
- [spring_annotations_cheat_sheet](http://files.zeroturnaround.com/pdf/zt_spring_annotations_cheat_sheet.pdf)

```
http://howtodoinjava.com/java-tutorials-list-howtodoinjava 
https://blog.udemy.com/java-interview-questions
http://www.journaldev.com/2366/core-java-interview-questions-and-answers
https://www.javacodegeeks.com/wp-content/uploads/2017/01/Spring-Framework-Cookbook.pdf
http://www.java2novice.com
```



## Debug in PCF
This is the three steps which we need to follow to debug a PCF application:
```
1) cf set-env spring-music JBP_CONFIG_DEBUG '{enabled:true}'
2) Create an SSH tunnel: cf ssh -N -T -L <localport>:localhost:<remote port> spring-music
3) Go to Intellij and setup a remote debug profile. Give the localhost post in the dialog box.
```
```
Anwar's email id - achirakkattil@pivotal.io
```
What are the steps in breaking a monolith – into micro services?
Is it mandatory to have 1 microservice aligned to only 1 database or persistence
If there is a need to have 1 microservice to connect to multiple databases (or even multiple tables within a database) – will it be okay? Will we miss the loose coupling?
 
In a shopping ecommerce monolith application: if you need to cloudify what could be the steps
 
-          There are 3 main modules - Orders, shopping, inventory are key ones. There is a search which operates on all the 3 modules
-          Will you create a search microservice? How does it work?
-          How does authentication work if you are using an Active Directory (for internal users) and if you need to cloudify?

1. 1	SOA vs Microservices differences
1. 2	Networking knowledge
1. 3	What is microservice architecture 
1. 4	What are patterns used in microservice architecture how do we use it (use case scenario)
1. 5	Approach to develop microservices
1. 6	What is cloud native
1. 7	12 factors explain about few of the factors
1. 8	Experiences in architect solutioning 
1. 9	Types of NoSQL databases - like Document, Key value, wide column
1. 10	Experiences in PCF
1. 11	How to store data in mongo and how do we retrieve
1. 12	Scenario based - Assume domain like Airtel, telstra how to plan & arrive at the microservices for these
1. 13	How do we develop a microservice following DDD
1. 14	Knowdlege on CI/CD process and tools
1. 15	PCF - advantages
1. 16	PCF - dashboard uses
1. 17	PCF - logs to view logs, grey log, splunk server
1. 18	Microservice
1. 19	Sandbox data - how to access from micro service
1. 20	what & why micro service design of micro service
1. 21	advantages of micro service
1. 22 what is a Service and REST service