# How to - Routing #


In play you can use 2 routing styles.


## Static routing ##

### route file ###

```scala

GET         /printConf                        controllers.ShowCasesController.printConf
```


### sbt.build ###


```scala

routesGenerator := StaticRoutesGenerator
```


### calling controller from another controller ###


```java

public class ShowCasesController extends Controller {

   public static Result index() {
       return InnerController.index();
   }

}
```


## DI routing with Guice ##

### route file ###


```scala

GET         /printConf                        @controllers.ShowCasesController.printConf()
```


### sbt.build ###

```scala

routesGenerator := InjectedRoutesGenerator
```

### calling controller from another controller ###

```java

import com.google.inject.Inject;

public class ShowCasesController extends Controller {

   @Injected
   private InnerController innerController;

   public Result index() {
       return innerController.index();
   }

}
```

## Which one use and why ##

**DI routing with Guice** starts with Play 2.4. **Static routing** is older. Play initiative is completely have DI routing with Guice because they dont want global states in Play which with Static routing exist.

## Informations ##

* [migration 2.4 dependency injection](https://www.playframework.com/documentation/2.4.x/Migration24) 
* [java DI](https://www.playframework.com/documentation/2.4.x/JavaDependencyInjection)
