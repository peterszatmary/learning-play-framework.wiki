# i18n in Play!

[i18n](https://en.wikipedia.org/wiki/Internationalization_and_localization) stands for Internationalization and localization.

How you can achieve i18n with Play ? Keep reading :)

In Play! project create files named  messages.<xxx>. <xxx> is information about language code [(ISO 639-2 language code)](https://www.loc.gov/standards/iso639-2/php/code_list.php) and optionally country code [(ISO 3166-1 alpha-2 country code)](http://data.okfn.org/data/core/country-list). Messages file store please in **conf/ **directory.


```scala

play.i18n.langs = [ "sk","en" ]
```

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


```html	
<h1>@Messages("index.text.input.password")</h1>
```

```java
Application.changeLang("en")
```

```java
	
Application.changeLang("sk")
```