# Building Play! application


## SBT Scala / Simple build tool

Play! uses SBT for building the applications.

* [SBT](http://www.scala-sbt.org/) uses [Ivy](http://ant.apache.org/ivy/) as dependency manager.
* **Differences beetwen %% and % :**  %% appends the scala binary version to the
artifact name. So if you're on 2.11.6 then %% "xx" is shorthand for %
"xx_2.11".
* (SBT) for more info if crash happen : /tmp/sbt0.log on Linux
* Sometimes play doesnt see changes like new play dependency in sbt.build. The activator needs to be reloaded or shutted down and started again.


