# i18n in Play!

[i18n](https://en.wikipedia.org/wiki/Internationalization_and_localization) stands for Internationalization and localization.

How you can achieve i18n with Play ? Keep reading :)

In Play! project create files named  messages.<xxx>. <xxx> is information about language code [(ISO 639-2 language code)](https://www.loc.gov/standards/iso639-2/php/code_list.php) and optionally country code [(ISO 3166-1 alpha-2 country code)](http://data.okfn.org/data/core/country-list). Messages file store please in **conf/** directory.

For example : en -> messages.en, en-US -> messages.en-US, fr -> messages.fr.


## Example with English and Slovak i18n mutation 

We create two i18n mutations. Is important let know Play! about it in **conf/application.conf**.


```scala

play.i18n.langs = [ "sk","en" ]
```

### Slovak mutation in file messages.sk

```scala
Scala
index.title=: Vitajte !
index.text.welcome=Vitajte !
index.text.email=Email
index.text.password=Heslo
index.text.input.email=Zadaj Email
index.text.input.password=Zadaj Heslo
index.text.login.ok=Prihlas
index.text.registration=Registracia
index.text.password_forgotten=Zabudol som heslo
```

### English mutation in file messages.en

```scala
index.title=\: Welcome \!
index.text.welcome=Welcome !
index.text.email=Email
index.text.password=Password
index.text.input.email=Type Email
index.text.input.password=Type Password
index.text.login.ok=Log In
index.text.registration=Registration
index.text.password_forgotten=I forgot password
```

### In view part 

We can call language prezentations (in message files) be keys with


```html	
<h1>@Messages("index.text.input.password")</h1>
```

### Changing the lang

Change to english 

```java
Application.changeLang("en")
```

Change to slovak

```java
Application.changeLang("sk")
```


For more information please see [Play! documentation about i18n](https://www.playframework.com/documentation/2.3.x/ScalaI18N).

... project link ....

Illustration photos :

![Slovak mutation](https://github.com/peterszatmary/just-like-that/blob/master/imgs/learning-play/i18n/sk-i18n-play.png)

![English mutation](https://github.com/peterszatmary/just-like-that/blob/master/imgs/learning-play/i18n/en-i18n-play.png)