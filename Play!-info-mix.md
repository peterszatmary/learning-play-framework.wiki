# Play! info mix

## Links

## Some notes

* Deadbolt2 problems described with using JPA [https://github.com/schaloner/deadbolt-2-java/blob/master/QuickStart.md](https://github.com/schaloner/deadbolt-2-java/blob/master/QuickStart.md)

* when you see in terminal

```shell
Warning: node.js detection failed, sbt will use the Rhino based Trireme JavaScript engine instead to run JavaScript assets compilation, which in some cases may be orders of magnitude slower than using node.js.
```

... you need to install Nodejs (for example on Debians apt-get install nodejs). Reason is [performance](https://devcenter.heroku.com/articles/using-node-js-to-perform-javascript-optimization-for-play-and-scala-applications)  when play run javascript it can be much faster with Nodejs.

* [ebean](http://www.avaje.org/) deprecated, use JPA instead.
reasons  : [1](https://github.com/playframework/playframework/issues/1518?source=c) , [2](http://stackoverflow.com/questions/20836923/difference-between-jpa-and-ebean-play-framework)

