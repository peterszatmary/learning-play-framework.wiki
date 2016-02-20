# Configuration files and production mode #


Default configuration file in Play! is **conf/application.conf**

You can create more than one and include together.


Fine example is one config file per target enviroment.

## One config file per target enviroment ##

application.conf


```java

include "dev-env.conf"
#include "pretest-env.conf"
#include "test-env.conf"
#include "preprod-env.conf"
#include "prod-env.conf"
```
You use just one for your environment. All conf files are in same directory like application.conf and contains key value pairs like traditional application.conf does.



## Changing configuration without recompiling ##

Its possible everytime you change right conf file and restart app.


### Config file is part of your app ###


**conf/application.conf**

```java

include "production.conf"

db.default.driver=com.mysql.jdbc.Driver
db.default.url="jdbc:mysql://localhost:3306/SoaPresentation"
db.default.username=root
db.default.password=newlife
db.default.jndiName=DefaultDS
jpa.default=defaultPersistenceUnit
```

**conf/production.conf**


```java

selectOne.delay=80
selectOne.exception=true
selectAll.delay=20
selectAll.exception=false
addOne.delay=30
addOne.exception=false
deleteOne.delay=40
deleteOne.exception=false

```

**Reading it in app**

Reading is same. With **Play.application().configuration().getXXX**

Find your conf files and change it (this path you get after deploy, but you have to have deployed app now):

path **/<path-to-app>/target/universal/stage/conf** 

just restart app :

```java

<path-to-your-app>/target/universal/stage/bin/<script-with-name-of-your-app> -Dhttp.port=XXXX
```


### Config file is not part of your app ###

- Best in my opinion is do new config file and separate it from your app.
Why ? It can be everywhere regardless your app. Thats the point.


**conf/application.conf**

```java

db.default.driver=com.mysql.jdbc.Driver
db.default.url="jdbc:mysql://localhost:3306/SoaPresentation"
db.default.username=root
db.default.password=newlife
db.default.jndiName=DefaultDS
jpa.default=defaultPersistenceUnit
```


**<some-crazy-usefull-path>/production.conf**


```java

selectOne.delay=80
selectOne.exception=true
selectAll.delay=20
selectAll.exception=false
addOne.delay=30
addOne.exception=false
deleteOne.delay=40
deleteOne.exception=false

```

Find your conf files and change it (this path you get after deploy, but you have to have deployed app now):

path **/<path-to-app>/target/universal/stage/conf** 

just restart app :

```xml

<path-to-your-app>/target/universal/stage/bin/<script-with-name-of-your-app> -Dhttp.port=XXXX -Dconfig.file=<some-crazy-usefull-path>/production.conf
```



## Changing configuration without restarting app ##

Its not directly possible. But it is possible to do with load balancer and more than one instance. is is because you dont want that users something notice.

But simple idea stays. You must do restart for rereading of config values :


```xml

<path-to-your-app>/target/universal/stage/bin/<script-with-name-of-your-app> -Dhttp.port=XXXX 

or 

<path-to-your-app>/target/universal/stage/bin/<script-with-name-of-your-app> -Dhttp.port=XXXX -Dconfig.file=XXXX/XXXX/XXXX
```

## Properties of conf files ##

* the last one is used ( so you can have more the same keys, last is used)
* just plain text file (if i am not wrong :D )
* [more](https://www.playframework.com/documentation/2.3.x/ProductionConfiguration)
