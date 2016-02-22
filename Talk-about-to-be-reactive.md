# Talk about to be reactive


Play! framework is reactive. Thats why exists this post here. Play! is reactive because of [Akka](http://akka.io/) under hood. It uses [Netty](http://netty.io/) like web server but in future version Nettys place take the [Akka-HTTP](http://doc.akka.io/docs/akka-stream-and-http-experimental/2.0.3/java.html).

Akka-HTTP will offer at least more sophisticated backpressure solution. That means slowing down or accelerating the communication between client and server in time when is really need for it. If you need more information, I recommend you [Akka-HTTP great presentation](https://www.youtube.com/watch?v=y_slPbktLr0). 

Word "reactive" is just buzzword. You need add name to new things. But is the reactive approach really new ? Ehm i guess no ! For example Actor model was created in 1973 and how you can see in table 2 Actor model meets every single four points of reactive manifesto.

## Be reactive in other words means (more vague , user friendly words)

* meets reactive manifesto
* have minimal resource (CPU, RAM, threads) consumption (also for client also for server)
* non blocking at least
* do work just in case when is need for it. 
* threads are no waiting
* you can find more approaches that help be more reactive ([Histrix](https://github.com/Netflix/Hystrix) ...)
* push strategy, no pull strategy !!



## Combinations of reactive approaches.

Which reactive approaches can we combine with which other ones ? In table are just reactive approaches that i know.

| | Reactive Extensions | Reactive Streams | Vert.X (Verticles) | Actor model |
| --- | --- | --- | --- | --- |
| **Reactive Extensions** | x | OK | OK | OK |
| **Reactive Streams** | OK | x | OK | OK |
| **Vert.X (Verticles)** | OK | OK | x | possible with adaptor between them |
| **Actor model** | OK | OK | possible with adaptor between them | x |


Reactive streams have stronger concept and Reactive extension have better API. In future these two join to one. 

## Reactive manifesto and  reactive approaches

[Reactive manifesto](http://www.reactivemanifesto.org/) defines what does it mean be reactive. How this manifesto meets reactive approaches ?

In table are just reactive approaches that i know.

| | Reactive Extensions | Reactive Streams | Vert.X (Verticles) | Actor model |
| --- | --- | --- | --- | --- |
| **Responsive** | OK | OK | OK | OK |
| **Resilient (Fault tolerant)** | OK | OK (+ backpressure) | OK | OK |
| **Elastic (scalable)** | up to deployment | up to deployment | OK |OK |
| **Message driven** | x | x | OK | OK |


## Why is reactive way today interesting

In my opinion the reactiveness was interesting also few years ago. When you start with "new approach" you have to think at least a little bit about 

* what brings me the solution (ok now we know the pros) ?
* how change the development ?
* is really need for the new solution ?

Today is really big need for the reactive approaches. Just take Facebook like really good example. Just one page have to deal with circa billion (1 500 000 000) users and be fast enough also on tablets also on mobiles on every single device regardless to its power. Is logical that you need in this case do something. A few years ago really Facebook created [BigPipe](https://www.facebook.com/notes/facebook-engineering/bigpipe-pipelining-web-pages-for-high-performance/389414033919/).  

If you have small or typical application with typical workflow, typical number of users, you probably dont need to use reactive approach. (typical in this case means not enormous or big number or size)


### Few use cases

Latency over time is smaller. See the [latency over time app](http://www.eecs.berkeley.edu/~rcs/research/interactive_latency.html). Huge difference between internet packet latency and other latency tells us that reactive approach may be the best for [accelerating existing web applications](http://www.internetlivestats.com/). Reactive approach can wipe off these differences. 

But you can also use it when you need accelerate for example application that just very often read and write data to your slow HDD.

Why latency matter when we are talking about reactive approach ? See the section (Be reactive in other words means) for key words : **non blocking** or **not waiting**. That means that with reactive approach your next line of code (operation) is not waiting for previous operation results == **less overhead**, **smaller latency, faster application**.


