The Jakarta MVC specification uses strings to refer to views. This means that
you typically return the name of a view from a controller method to
select it for rendering like this:

```java
@GET
public String get() {
  return "user-list.jsp"
}
```

MVC Toolbox provides a more type-safe way to refer to views. The idea
is to define a Java enum with one constant for each of your views.
Then you add `@ViewName` annotations to these constants to map them to
view names.

```java
public enum Views {

  @ViewName("user-list.jsp")
  USER_LIST,

  @ViewName("user-details.jsp")
  USER_DETAILS,

  @ViewName("user-edit.jsp")
  USER_EDIT,

  // ...
  
}
```

Now you can modify your controllers to use the new enum. You will have to do
these two things for each controller method:

1. Change the method return type to `Views` (or however you name your enum).
2. Return the corresponding enum constant instead of a string literal. 

```java
@GET
public Views get() {
  return Views.USER_LIST;
}
```

A few additional notes about this mechanism:

* Please note that you have to use the annotation `@ViewName` on your enum
  constants and not MVC's `@View` annotation. That's basically because
  the standard `@View` annotation has been defined in a way that doesn't allow
  it to be placed on enum constants. Because of this restrictions MVC Toolbox
  has defined a separate annotation for that purpose.
* Please also not that this mechanism only works if you return the enum 
  constant directly from the controller method. Other ways of selecting a view
  like using `@View` or returning a `Viewable` aren't supported.
