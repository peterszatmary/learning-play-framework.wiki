# Scala code called from java with Play!

## Scala ##

```scala

package core.scala

class ScalaExample {
    def helloWorld(message : String) : String = {
      return "Hello " + message + " from scala in Java.";
    }
}
```

## Controller method


```java

public Result scala() {
        ScalaExample sc = new ScalaExample();
        String helloFromScalaInJava = sc.helloWorld("Senacor");
        return ok(helloFromScalaInJava);
    }
```

## Routes ##


```scala
GET         /scala    @controllers.Application.scala()
```

## Result ##


![Scala in Java](https://github.com/peterszatmary/just-like-that/blob/master/imgs/learning-play/scalainjava.png)
