The `<t:select>` tag renders a standard HTML select element. It offers the following features:

* Provides a simple way to dynamically render option elements
* Automatically selects the "current" value(s) from a model property
* Supports selecting a single or multiple options
* Applies additional CSS class in case of validation errors

## Preparing the options

A HTML select element always needs a list of option child elements to represent
the things that the user can select.

As in most real world use cases the list of options is dynamically determined
at runtime, MVC Toolbox requires you to prepare the options in the controller
and put them into the model for rendering.

A single option is represented by the class `SelectOption`. The constructor
of this class requires you to specify a `value` and a `label`. This is
very similar to JSF's `SelectItem` class.

The following example shows how to create a list of options and store it in
the model:

```java
models.put("pageSizes", Arrays.asList(
    new SelectOption(10, "10"),
    new SelectOption(25, "25"),
    new SelectOption(50, "50")
));
```

The value of an option has the type `Object`. This allows you to use different
values like strings, integers, enums, etc. But please note that you should
only use values which JAX-RS can later bind to Java types. 

## Using the JSP tag

To render the select element, you will have to use `<t:select>` and a nested
`<t:options>` tag. The `<t:options>` tag should refer to the list of 
`SelectOption`s using the `items` parameter.

```xml
<t:select name="pageSize">
  <t:options items="${pageSizes}"/>
</t:select>
```

This will render the following HTML fragment.

```xml
<select name="pageSize">
  <option value="10">10</option>
  <option value="25">25</option>
  <option value="50">50</option>
</select>
```

If you render the select element this way, the browser will automatically 
select the first option in the list. But usually you will want to preselect 
one of the values yourself. You can do this by specifying the "current value"
with the `model` attribute like this.

```xml
<t:select name="pageSize" model="${currentPageSize}">
  <t:options items="${pageSizes}"/>
</t:select>
```

If `${currentPageSize}` evaluates to `25`, the following HTML is rendered.

```xml
<select name="pageSize">
  <option value="10">10</option>
  <option value="25" selected="selected">25</option>
  <option value="50">50</option>
</select>
```

Please not the the value referred to by the `model` attribute has to match
a `value` properties of one of the `SelectOption`s for the tag to work correctly. 

## Selecting multiple values

The `<t:select>` tags also supports to select multiple values instead of just
a single one. To do so you will have to:

* Add the standard HTML attribute `multiple="multiple"` to the tag
* Specify the size of the rendered list by setting the `size` attribute
* Refer to a collection of values instead of a single one with the `model` 
  attribute to represent the initial selection.

The following example shows how to change the  

```xml
<t:select name="languages" model="${selectedLanguages}"
          multiple="multiple" size="5">
  <t:options items="${availableLanguages}"/>
</t:select>
```

## Validation

You can use the `errorClass` attribute to specify a CSS class that should be 
added if the `BindingResult` contains a binding or validation error for the 
corresponding parameter.

```xml
<t:select name="pageSize" model="${currentPageSize}"
          errorClass="validation-error">
  <t:options items="${pageSizes}"/>
</t:select>
```

## Dynamic attributes

The tag is using JSP's *dynamic attributes* to implement something similar to 
JSF's pass-through attributes. This means that all other attributes you specify 
for the JSP tag will be rendered as attributes of the resulting `<select>` 
element.

So if you specify some arbitrary attribute like `data-foo` for the tag:

```xml
<t:select name="pageSize" data-foo="bar">
  ...
</t:select>  
```

It will be passed though to the rendered HTML element:

```html
<select name="pageSize" data-foo="bar">
  ...
</select>  
```
