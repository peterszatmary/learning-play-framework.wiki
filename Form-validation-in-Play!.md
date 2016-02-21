# How to - Form validation #

You can use :

* Bean validation
* custom validation with implementing **List<ValidationError> validate()** in form data.
* you can use also custom validation with bean validation.


### Bean validation ###

Play uses bean validation anotations in **play.data.validation.Constraints* package.

Examples:


```java

@Required
@Email
@NotNull

...
```


### Custom validation ###

Form has own data. Here the data part is **RegistrationData** class.


```java

Form<RegistrationData> regForm
```

If you call binding play use your **List<ValidationError> validate()** method to do implicit validation.


```java

Form<RegistrationData> regForm = form(RegistrationData.class).bindFromRequest();
```

Implementation of validate method. If no error occures return **null**.

```java

 public List<ValidationError> validate() {

        final List<ValidationError> errors = new ArrayList<ValidationError>();

        //TODO email
        if (email == null || email.isEmpty()) {
            errors.add(new ValidationError("email", "No email was given."));
        }

        ...

        if(errors.size() > 0) {
            return errors;
        }
        return null;
    }
```



### Both ###

* When you use Bean validation with custom validation form is validate first with Bean validation and if no error occurs than validation continues with custom validation ( **List<ValidationError> validate()** ).  
* I found this like a problem. I want user tell about all errors. So in my opinion if you want same you must choose - Bean validation or custom validation.

### Validation knowledges ###

* you can call form.get() after if form.hasErrors() is false. Otherwise you get IllegalStateException. 
