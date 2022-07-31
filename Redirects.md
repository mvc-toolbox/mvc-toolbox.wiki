The Jakarta MVC specification supports a way for letting the controller 
redirect the user to a new URL by returning a special string like this:

```java
@Controller
@POST
public String someMethod() {
  return "redirect:/some/url"
}
```

However, doing redirects this way has several drawbacks:

* You have to construct the URL yourself using string concatenation. This
  usually leads to very ugly code, especially if you have many path and
  query parameters.
* You have to do the URL encoding yourself. As encoding rules for path and
  query segments are different, doing it correctly isn't as easy as it seems.

Therefore MVC Toolbox ships with a simple helper class called `Redirect`.

## Basic usage

Basically `Redirect` is a builder like class which helps you to construct
the value to return from your controller so that Jakarta MVC can perform 
the corresponding redirect.

The redirect shown in the example above can be created using `Redirect` 
like this:

```java
return Redirect.to("/some/url").build();
// --> redirect:/some/url
```

Now that doesn't look much simpler compared to the standard way, right? 
It gets more interesting if you want to set path parameter. 
The `Redirect` class supports parameters like this:

```java
return Redirect.to("/user/{name}")
    .set("name", "chkal")
    .build();
// --> redirect:/user/chkal
```

So basically you can define a path template and set the values of predefined
parameters using the `.set(...)` method. Of course the values are usually 
determined at runtime which works fine with this API.

```java
return Redirect.to("/user/{name}")
    .set("name", user.getUsername())
    .build();
// --> redirect:/user/chkal
```

The value you specify can contain arbitrary characters. The `Redirect` class 
will handle the correct encoding for your:

```java
return Redirect.to("/user/{name}")
    .set("name", "Christian Kaltepoth")
    .build();
// --> redirect:/user/Christian%20Kaltepoth
```

If you set parameters which don't have a matching parameter in the URL 
template, they will be automatically added as query parameters:

```java
return Redirect.to("/user/{name}")
    .set("name", "chkal")
    .set("details", "true")
    .build();
// --> redirect:/user/chkal?details=true
```

The value of a parameter isn't restricted to strings. You can use other
types as well. For other types `Redirect` will use `toString()` to create
the string representation. This is especially useful if have numeric 
parameters like IDs which is very common for URLs:

```java
return Redirect.to("/customer/{number}")
    .set("number", 123456)
    .build();
// --> redirect:/customer/123456
```
