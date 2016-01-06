## Basic usage

The `<t:form>` tag is a very simple tag. Basically it just allows you to specify the `action` relative to the application path of your application. This way you won't need to use `${mvc.basePath}` to create a absolute URL yourself.

Imagine your controller looks like this:

```java
@Path("/foobar")
@Controller
public class MyController {
  /* ... */
}
```

In this case you can use the `<t:form>` tag like this to refer to this controller:

```xml
<t:form action="/foobar" method="POST">
  ...
</t:form>
```

Assuming your context path is `/myapp` and your application path is `/mvc` the tag will render like this:

```html
<form action="/myapp/mvc/foobar" method="POST">
  ...
</form>
```

## Dynamic attributes

The tag is using JSP's *dynamic attributes* to implement something similar to JSF's pass-through attributes. This means that all other attributes you specify for the JSP tag will be rendered as attributes of the resulting `<form>` element.

So if you using this in your JSP page:

```xml
<t:form action="/foobar" method="POST" data-foo="bar">
  ...
</t:form>
```

You will get:

```html
<form action="/myapp/mvc/foobar" method="POST" data-foo="bar">
  ...
</form>
```