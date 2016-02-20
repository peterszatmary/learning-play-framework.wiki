# Passing messages to views #

* ## if you stay in page use view parameter ##


```java

return badRequest(views.html.registration.render(Messages.get("registration.not.sucessfull"), form));
```


```java

@(message : String, registrationForm: Form[core.pl.formdata.RegistrationData])

...

@if(message != null || message != "") {
   <p class="notValidText">@message</p>
}
```




* ## if you redirect use flash scope messages ##


```java

flash("registrationSuccess", Messages.get("registration.sucessfull"));
return redirect(routes.Application.index());
```


```java

<p class="notValidText">@message</p>
@if(flash.containsKey("registrationSuccess")) {
   <p class="validText">
     @flash.get("registrationSuccess")
   </p>
}
```

* ## if you need more durational messages use session scope. Same like flash just use scope instead keyword scope. ##