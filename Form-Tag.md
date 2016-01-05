The `<t:form>` is a very simple tag. Basically it just allows you to specify the `action` relative to the application path of your application. This way you won't need to use `${mvc.basePath}` to create a absolute URL yourself.

So you can use the tag like this:

```xml
<t:form action="/foobar">
  ...
</t:form>
```

Assuming your context path is `/myapp` and your application path is `/mvc` the tag will render this:

```html
<form action="/myapp/mvc/foobar">
  ...
</form>
```

The tag is using the *dynamic attributes* feature of JSP. This means that all other attributes you specify for the JSP tag will be rendered as attributes of the resulting `<form>` element.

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