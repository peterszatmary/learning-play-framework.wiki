# Simple microservices with Play!

## Overview

* This article is about 3 microservices. One microservice calls another two.
* Microservices are simplified. At least communication between them is. In real world you will need message bus (kafka or activeMQ ...) to avoid direct communication and service discovery (Eureka ...) to abstract microservice calls from microservice location.
* REST calls are used ( REST is blocking ), also database is Mysql ( blocking ), the microservice calls them in non blocking way. Of cource best aproach is to have whole stack non blocking to have best performance or pure reactive application.

##  Microservices

* [play-main-microservice-app](https://github.com/peterszatmary/play-main-microservice-app) is main microservice that communicates with both service-one and service-backend. [Wiki pages](https://github.com/peterszatmary/play-main-microservice-app/wiki/Play!-reactive-microservices-example) for more info.
* [play-service-one](https://github.com/peterszatmary/play-service-one) is representing "bussiness logic". [Wiki pages](https://github.com/peterszatmary/play-service-one/wiki/Service-One) for more info.
* [play-service-backend](https://github.com/peterszatmary/play-service-backend) is microservice with Mysql database. [Wiki pages](https://github.com/peterszatmary/play-service-backend/wiki/Service-Backend) for more info.

## Communication

[play-main-microservice-arch](https://github.com/peterszatmary/play-main-microservice-arch) calls and uses [play-service-backend](https://github.com/peterszatmary/play-service-backend) and [play-service-one](https://github.com/peterszatmary/play-service-one). There is no other communication.

