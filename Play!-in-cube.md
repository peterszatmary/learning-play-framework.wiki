# Play! in cube



* ## Learning ##

- not so much learning oportunities. 
- if you find books , tutorials than because of nature of Play! (no backward compatibility) become these information sources fast old.
- no backward compatibility between major version
- activators are fast and great start, you can find many activators


* ## Develop ##

- efektivne, na zaciatku pomalsie, potom uz vdaka mensiemu codeprintu rychlo, pohodlne.
- SBT uses own classloader so hot reloading is possible.


* ## Testing ##

- Selenium in core
- you can test almost every single piece off your application

* ## Security ##

- ????

* ## Build ##

- SBT scripts can be very complicated
- SBT is in dev mode slow and resource consuming

* ## Deploy ##

- not need for a application server (full stack)
- need for a reverse proxy (nginx)
- if more than one instance - load balancer (nginx)
- activator stage (creates all jars and start script) you need just java !!
- activator dist (creates zip with all in it)
- for a running on application servers sbt plugins


* ## Debugg

- ???

* ## Scale

- TOD (Gatling testing)

* ## Maintain

- no backward compatibility

* ## Share (Komunity)

- da sa na stackoverflowe najst co treba ak je problem.
- komunita celkom OK

- more API is Scala API, Java API is in some cases totally missing and you need use Scala instead of Java. (If you are Java developer like me you will be not so happy.)

# Techie lunch #

* **Characteristic** what is play, why is good (reactive). = Peto
* ** Dramatically improved developer productivity ** : hot reload = Peto
* ** Error handling ** : view part and routes are compiled to Scala ! = Peto
* ** templating twirl ** = Peto
* ** testability ** = Mato
* ** backward compatibility ** = Peto
* ** restfull , no Servlet API ** = Peto
* ** Comunity, learning sources, activators ** = Peto
* ** Scala is first, Java second ** = Peto
* ** deploying ** = Pato
* ** evolutions of DB concents** = Pato
* ** security modules** = Pato
* ** flexibility ** : hooks, thread pools, application.conf. Just about everything in Play is pluggable, configurable, and customizable. ** You have choice ** : to add other frameworks, to choose templating, choose database, choose almost everything. = = Modularity  = Peto
* ** future ** akka-http, streams, Play will be in core rewritten. big changes.
* ** SBT ** : powerfull but huge and complicated = Peto
** Non blocking : ** code that runs in future (Promises). Watching out libs non blocking. = Peto
