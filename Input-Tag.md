The `<t:input>` tag renders a standard HTML input element. It offers the following features:

* Renders the initial value of the input
* Applies additional CSS class in case of validation errors

## Basic usage

When using the tag you can refer to a arbitrary model property using the `model` attribute. The value of the
attribute will be used for the initial value of the input element.

```xml
<t:input name="text1" type="text" model="${someInitialValue}"/>
```

## Validation

You can use the `errorClass` attribute to specify a CSS class that should be added if the `BindingResult` contains a binding or validation error for the corresponding parameter.

```xml
<t:input name="text1" type="text" model="${someInitialValue}"
         errorClass="validation-error"/>
```

## Dynamic attributes

The tag is using JSP's *dynamic attributes* to implement something similar to JSF's pass-through attributes. This means that all other attributes you specify for the JSP tag will be rendered as attributes of the resulting `<input>` element.

So if you specify some arbitrary attribute like `placeholder` for the tag:

```xml
<t:input name="text1" type="text" model="${someInitialValue}" 
         placeholder="Some placeholder text"/>
```

It will be passed though to the rendered HTML element:

```html
<input name="text1" type="text" value="Foobar"
         placeholder="Some placeholder text"/>
```

## Full usage example

The following example shows how to use `<t:input>` to:

* Populate the input element with an initial value
* Validate the submitted value
* Highlight input elements with validation errors

It is good practice to create a separate class which represents the data the user has to enter into the form. You should use `@FormParam` to bind submitted data to bean properties and add Bean Validation annotation like `@Length` to specify any constraints on the data.

```java
public class InputForm {

  @FormParam("text1")
  @Length(min = 5, message = "Please enter at least 5 characters")
  private String text1;

  /* more properties + getters + setters */

}
```

Now you can create the form in your JSP page. A simple form for the class could look like this:

```xml
<t:form action="/input" method="POST">

  Text: 
  <t:input name="text1" type="text" value="${form.text1}"
           errorClass="invalid" placeholder="Please enter some text"/>

  <input type="submit">Submit</input>

</t:form>
```

You may wonder what `${form.text1}` is. I'll explain this in the section describing the controller. The other parts of this JSP should be easy to understand. For more information about `<t:form>` please refer to [[Form tag]].

The corresponding controller responsible for the form could look like this:

```java
@Controller
@Path("/input")
public class InputController {

  @Inject
  private Models models;

  @Inject
  private Messages messages;

  @Inject
  private BindingResult bindingResult;

  @GET
  public String get() {

    // populate the model with initial values
    InputForm form = new InputForm();
    form.setText1("Foobar");
    models.put("form", form);

    return "input.jsp";
  }

  @POST
  public String post(@BeanParam @Valid InputForm form) {

    // in case of errors render the view again
    if (bindingResult.isFailed()) {
      models.put("form", form);
      return "input.jsp";
    }

    // process the form data
    messages.add("You entered:  " + form.getText1());
    return "redirect:/input";
  }

}
```

So what happens here? When the page is first requested, MVC will invoke the `get()` method of the controller. This method creates a new form object and populates it with values we want the form to display. The form object is stored in the model using the key `form`. The JSP file references this object to get the initial value for the input element.

When the user submits the form, MVC will create a new instance of `InputForm`, bind the data to the bean properties and validate it. Then the controller's `post()` method will be invoked. The controller can now check if there are any validation errors in the submitted data. If there is at least one error, the form is stored in the model using the same key as before. This means that the user will get the previously submitted values when the page is rendered again. If the validation for a specific parameter failed, the corresponding `<t:input>` tag will add the `invalid` CSS class to the element. This should change the appearance of the `<input>` element in a way that indicates the error. The user can now fix the error and submit the form again.

If the validation of a form submit passes without detecting any errors, the controller can call the actual business code to process the request. In this simple example the controller just queues a message and redirects the user back to the page.

I hope this helps to understand the overall idea. :smiley: 