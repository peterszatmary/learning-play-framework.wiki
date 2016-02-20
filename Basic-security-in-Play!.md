# Basic security in Play #


## Session ##

* With Play 2, a session is a cookie that lives on the client side.
* Critical data shouldn’t be stored in
session.
* If the user clears his cookies or closes the browser, they’ll be lost.
* The cookie session is a hash of key/values, signed but not encrypted.
* It’s signed against a secret key
* in the file *conf/application.conf* . The property *application.secret* defines the hash the cookie is signed against. (SHA1 algorithm is used)
* Every time a request is received, Play 2 verifies that the cookie hasn’t been tampered with.
* application.secret is deprecated, use play.crypto.secret instead


```java

play.crypto.secret = "lunchin_secret"
```



## Cross-site scripting (XSS) ##

* through vulnerable inputs attacker sends own evil Javascript.
* Play 2 by default, will escape any content entered by the user.



```javacsript

from:

<script>alert("hello user");</script>


to: 

&lt;script&gt;alert(&quot;hello user&quot;);&lt;/script&gt;
```

You can turn of this perfect feature by **@@Html(..)**

## SQL injection ##

* protection in standard way. Just dont use +



## Cross-site request forgery (CSRF) in Play 2.4.x ##

* [CSRF play](https://www.playframework.com/documentation/2.4.x/JavaCsrf)
* from Play 2.2.x to 2.4.x CSRF protection changed. Old one in version 2.2.x.
* two ways how define protection : **global** (to all request or actions or.. i dont know),** action based** (if you know which action protect)
* the protection is simpler like in version 2.2.x
* **Global** version brings all actions to death (i dont know how it actually should work)

* [CSRF in cz](https://www.zdrojak.cz/clanky/co-je-cross-site-request-forgery-a-jak-se-branit/)
* [if you dont know](https://en.wikipedia.org/wiki/Cross-site_request_forgery)
* Play2 by default dont protect you against CSRF (big minus)
* Play 2 provides a simple mechanism that prevents cross-site request forgery attacks: the only way to secure critical actions properly is to issue an authenticity token. The idea is to generate a unique token on the form for a given user and check that this same token is submitted with the form.
* **CSRF** : **precondition is logged on user !** CSRF just for parts of application where user is logged in !!!


** Action based protection : **

**sbt.build**

add dependecy module filters

```scala

libraryDependencies ++= Seq(
  ....,
  filters
)
```

** Configuration **


* in conf/application.conf
* you can avoid it (my test was without it)

```java

play.filters.csrf.token.name
play.filters.csrf.cookie.name
play.filters.csrf.cookie.secure
play.filters.csrf.cookie.name
play.http.session.secure
play.filters.csrf.body.bufferSize
play.filters.csrf.token.sign
```

** @RequireCSRFCheck **

- add on controller method that perform user input data 
- perform CSRF check 

** @AddCSRFToken **

- add to method that is responsible for rendering the forms
-  it generates a CSRF token if not already present on the incoming request



** View forms : **

* In your forms you need **enctype="multipart/form-data"** and action add in **@helper.CSRF(..)** call

```scala

<form action="@helper.CSRF(routes.controller.method)" method="post" enctype="multipart/form-data">
```

It will generate url like this for example:


```java

/method?csrfToken=992d0ffd05ea9732909ee9c9d516da4f9ee7f854-1442319278430-d0e8ce249eb1eaf4ad3abb9f
```

You can see better here :


```java

<form action="/method?csrfToken=992d0ffd05ea9732909ee9c9d516da4f9ee7f854-1442319278430-d0e8ce249eb1eaf4ad3abb9f" method="post" enctype="multipart/form-data">
```

* play can add token also in hidden field in form if you like.** @CSRF.formField** I dont tried it.


* **If play recognize bad token (hacking purposes)** :

![Security unauthorized](https://github.com/peterszatmary/learning-play-framework/blob/master/images/security/unauthorized-play.png)

* **How i tested it**

* i added @RequireCSRFCheck to method but in wiew i dont added @helper.CSRF (can be OK ?)