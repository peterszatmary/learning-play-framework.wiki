# Play! info mix

## Play! links 

* [Node.js vs Play](https://www.youtube.com/watch?v=b6yLwvNSDck)
* [BigPipe using Play, RxJava, and Hystrix](http://www.typesafe.com/activator/template/play-bigpipe-with-rxjava-hystrix)
* [Many play usefull activators](https://www.typesafe.com/activator/templates) 
* [Ybrikmans Blog](http://www.ybrikman.com/writing/2014/03/10/the-ultimate-guide-to-getting-started/)
* [Play under hood](https://www.packtpub.com/books/content/handling-long-running-requests-play)
* [Gilt and microservices with scala and play](http://readwrite.com/2014/05/08/gilt-eric-bowman-interview-scala-rails-jvm-reactive-platform)
* [Play framework and LinkeidIn](https://www.youtube.com/watch?v=4b1XLka0UIw)
* [Play with linkedin](https://engineering.linkedin.com/play/play-framework-linkedin)
* [How is Akka used in Play!] (http://stackoverflow.com/questions/22718905/how-is-akka-used-in-play)
* [Play Framework: async I/O without the thread pool and callback hell](https://engineering.linkedin.com/play/play-framework-async-io-without-thread-pool-and-callback-hell)

##  Other links

* [What is reactive programming](https://medium.com/reactive-programming/what-is-reactive-programming-bc9fa7f4a7fc)
* [Introduction to reactive programming](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754)
* [Quick start with reactive programming](https://d396qusza40orc.cloudfront.net/reactive/lecture_slides/week8-0.pdf)
* [rxjava-jdbc](https://github.com/davidmoten/rxjava-jdbc)
* [Performance of frameworks](https://www.techempower.com/benchmarks/)
* [Concurrent Programming for Scalable Web Architectures](http://berb.github.io/diploma-thesis/original/index.html)
* [Threaded vs. Evented](http://mmcgrana.github.io/2010/07/threaded-vs-evented-servers.html)
* [Why events are bad idea] (https://www.usenix.org/legacy/events/hotos03/tech/full_papers/vonbehren/vonbehren_html/index.html)

## Some notes

* Deadbolt2 problems described with using JPA [https://github.com/schaloner/deadbolt-2-java/blob/master/QuickStart.md](https://github.com/schaloner/deadbolt-2-java/blob/master/QuickStart.md)

* when you see in terminal

```shell
Warning: node.js detection failed, sbt will use the Rhino based Trireme JavaScript engine instead to run JavaScript assets compilation, which in some cases may be orders of magnitude slower than using node.js.
```

... you need to install Nodejs (for example on Debians apt-get install nodejs). Reason is [performance](https://devcenter.heroku.com/articles/using-node-js-to-perform-javascript-optimization-for-play-and-scala-applications)  when play run javascript it can be much faster with Nodejs.

* [ebean](http://www.avaje.org/) deprecated, use JPA instead.
reasons  : [1](https://github.com/playframework/playframework/issues/1518?source=c) , [2](http://stackoverflow.com/questions/20836923/difference-between-jpa-and-ebean-play-framework)

* we didnt use [Akka-HTTP](https://www.youtube.com/watch?v=y_slPbktLr0) in this project but rather standard Netty because [see](https://www.playframework.com/documentation/2.4.x/AkkaHttpServer).
Actually [Akka-HTTP](http://doc.akka.io/docs/akka-stream-and-http-experimental/1.0-M2/scala/http/) is written for typesafe by [Spray creators](https://www.typesafe.com/blog/typesafe-gets-sprayed). (Spray creators creates Akka-HTTP. 

* [Reactive streams] (https://www.playframework.com/documentation/2.4.x/ReactiveStreamsIntegration) in Play! are highly experimental. There is no Java API for now ! (v 2.4)

* Future of Play! is Akka-HTTP with reactive streams.

* Non blocking in Play! is [The Play WS API](https://www.playframework.com/documentation/2.4.x/JavaWS), [Sending/receiving messages to/from Akka actors](https://www.playframework.com/documentation/2.4.x/JavaAkka)

* Play project structure has changed few times with new versions

* **Twirl** Play! use for view rendering [Twirl](https://github.com/playframework/twirl) templating. Is default but you can use others. Is non component based but you have helpers with dynamic html elements in it. Is compiled == type checking, your IDE can helps you like with java code. (type checking). Your views are just scala functions so you can call it. Type checking on compile time.

* [Play! hooks](https://www.playframework.com/documentation/2.4.x/SBTCookbook)

* By default is Play! intended work with short requests. If you have not, long request block the Akka component of Play! app. (Akka thread pool is saturating). It can be solved by [execution contexts](https://github.com/peterszatmary/learning-play-framework/wiki/Execution-context-in-Play!).

* **Flash scope** take 2 requests. Use flash scopes for redirects and rendering errors.

* **Session scope** for session uses Play! cokkies. That means that you have max. 4Kb memmory for session and your data are stored to client side in ecrypted form. Everything is Key, Value pair (Strings).

* [SBT and Nexus](https://books.sonatype.com/nexus-book/reference/sbt.html)

* [Creating standalone version of Play! app](https://www.playframework.com/documentation/2.1.x/ProductionDist)

* **Play! alternatives** [Spray](http://spray.io/introduction/), [Xitrum](https://github.com/xitrum-framework/xitrum) 



* **Composition** is very usefull and important behaviour or practice. Do complicated things like many easy and small stuffs. With Java Play! you can use [composition](https://www.playframework.com/documentation/2.0/JavaActionsComposition). With Scala Play! is more easy do this because Java doesn’t support first class functions. Composition can be done with [WS library](https://www.playframework.com/documentation/2.3.x/JavaWS) but it is not so good because when you change your router you need to think about changing also WS calls urls.

* ```Promise<Result>``` over ```Result```

* code in controller methods must be thread safe ! watch out !

* stateless == thread safe

* **Threaded vs. Evented servers** : **threaded** server gives for request thread from pool, when is done put thread back to pool. 1 thread per 1 request paradigm. Use blocking IO. **Evented** : have one thread/process per CPU core and uses non blocking IO. **In a threaded server, threads spend most of time idle and waiting on I/O. And thats the point !** Play! uses [evented server](https://engineering.linkedin.com/play/play-framework-async-io-without-thread-pool-and-callback-hell).
