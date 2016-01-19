Most applications need to display some kind of *messages* to the user. 
JSF for example solves this by providing the `FacesMessage` class and 
methods to queue them for rendering.

## Using the API

To use the MVC Toolbox messages support, you will have to inject `MvcMessages` 
into your controller and then use the various `add()` methods to add 
messages for rendering.

```java
@Path("/foobar")
@Controller
public class MyController {

    @Inject
    private MvcMessages messages;

    public String someMethod() {

        // Add a simple info message
        messages.add("Awesome! This works!");

        // You can create errors like this
        messages.add(Message.Severity.ERROR, "Something went wrong");

        // Or you can construct the Message instance yourself
        messages.add(
            new MvcMessage(MvcMessage.Severity.ERROR, "Something went wrong")
        );

        return "view.jsp";

    }

}
```

**NOTE:** Please note that the `MvcMessages` class is `@RedirectScoped`. 
So you can redirect the user to a new URL from your controller. 
The messages will be preserved in this case and be rendered on the new page.

## Rendering messages manually

You can access the `MvcMessages` class in your view using the EL expression
`#{toolbox.messages}`. There are various `get*()` methods to retrieve all
messages or only those with a specific severity.

The simplest way to render all messages would be something like this:

```html
<c:if test="${not empty toolbox.messages.all}">
  <ul>
    <c:forEach var="message" items="${toolbox.messages.all}">
      <li>${mvc.encoders.html(message.text)}</li>
    </c:forEach>
  </ul>
</c:if>
```

**IMPORTANT:** Please note that you should always use `#{mvc.encoders.html(...)}`
to do proper HTML escaping.

In real world applications you will typically use different CSS styles depending
on the severity of the messages. If you are using [Bootstrap](https://getbootstrap.com/),
you could for example use something like this to display info messages:

```html
<c:if test="${not empty toolbox.messages.infos}">
  <ul class="list-unstyled alert alert-success">
    <c:forEach var="message" items="${toolbox.messages.infos}">
      <li>${mvc.encoders.html(message.text)}</li>
    </c:forEach>
  </ul>
</c:if>
<!-- Repeat for warnings and errors with corresponding styles -->
```

## Rendering using the JSP taglib

Instead of rendering the messages manually you can also use the [[Messages Tag]] provided by the JSP module.
