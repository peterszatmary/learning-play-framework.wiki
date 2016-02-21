# Testing in Play! #


You can test in Play! almost everything. Your views, controllers, routes, integration, acceptance tests ...
In this post we go through just few testing possibilities.
 

* View testing
* Controller testing by running action
* Junit testing
* Routing testing
* Integration testing
* Selenium testing
* [Specs2](https://www.playframework.com/documentation/2.4.x/ScalaTestingWithSpecs2) (acceptance testing)


## View Test: IndexViewTest.java

Because your view is just function you can call it and read the reasponse like string for example.

```java

package views;

import org.junit.Test;
import play.i18n.Messages;
import play.twirl.api.Content;
import testutils.PlayTestCredencials;
import static play.test.Helpers.*;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertTrue;
import static play.test.Helpers.contentAsString;
import static play.test.Helpers.contentType;
import static play.test.Helpers.fakeApplication;

public class IndexViewTest extends PlayTestCredencials {

    // point here is controll existance of strings in output
    @Test
    public void renderTest() {
        running(fakeApplication(), () -> { // runnable
                Content html = views.html.index.render("", null);
                assertEquals("text/html", html.contentType());
                // email label
                assertTrue(contentAsString(html).contains(Messages.get("index.text.email")));
                // password label
                assertTrue(contentAsString(html).contains(Messages.get("index.text.password")));
                // on index is video
                assertTrue(contentAsString(html).contains("flex-video"));
                // registration link
                assertTrue(contentAsString(html).contains(Messages.get("index.text.registration") + "</a>"));
        });
    }
}
```

###  PlayTestCredencials.java ###

Its my own class !! Reason why i created it is in class in comment.


```java

package testutils;

import org.junit.Before;
import play.mvc.Http;
import java.util.Collections;
import java.util.Map;
import static org.mockito.Mockito.mock;
import static play.test.Helpers.fakeRequest;

public class PlayTestCredencials {

    // without it the test cry -> java.lang.RuntimeException: There is no HTTP Context available from here.
    // from http://stackoverflow.com/questions/20206270/play-framework-2-2-1-create-http-context-for-tests
    @Before
    public void setUp() {
        Map<String, String> flashData = Collections.emptyMap();
        Map<String, Object> argData = Collections.emptyMap();
        Long id = 2L;
        play.api.mvc.RequestHeader header = mock(play.api.mvc.RequestHeader.class);
        Http.Context context = new Http.Context(id, header, fakeRequest().build(), flashData, flashData, argData);
        Http.Context.current.set(context);
    }
}
```


## Test by running action (controller action) : controllers/IndexTest.java


```java

package controllers;

import org.apache.http.client.methods.RequestBuilder;
import org.junit.Test;
import play.api.test.Helpers;
import play.i18n.Messages;
import play.mvc.Result;
import play.twirl.api.Content;
import testutils.PlayTestCredencials;
import static org.junit.Assert.*;
import static org.junit.Assert.assertTrue;
import static play.test.Helpers.contentAsString;
import static play.test.Helpers.fakeApplication;
import static play.test.Helpers.running;
import static play.test.Helpers.*;

public class IndexTest extends PlayTestCredencials {

    @Test
    public void testIt() {
        running(fakeApplication(), () -> { // runnable
            Result result = route(routes.Application.index()); // test by running actions
            assertEquals(OK, result.status());
            assertNull(result.redirectLocation()); // not redirected
        });
    }
}
```


## Junit Test

Classic unit testing like you know it


```java

public class FakeTest {
    // junit test under play
    @Test
    public void fake() {
        Logger.info("fake test starts");
        Assert.assertTrue(0 != 2);
        Logger.info("fake test ends");
    }
}
```

## Acceptance tests with Specs2 ##

I didnt use it. Link for [Specs2](https://www.playframework.com/documentation/2.4.x/ScalaTestingWithSpecs2).


## Running from console

### running all tests

```shell
./activator (test)
```

### running 1-N tests

```shell
./activator (test-only {name-of-test,...})
```