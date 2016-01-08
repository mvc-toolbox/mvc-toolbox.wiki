The `<t:select>` tag renders a standard HTML `select` element. 
It offers the following features:

* Provides a simple way to render a dynamic list of option elements
* Automatically preselects the "current" value(s)
* Supports selecting a single option or multiple ones
* Applies additional CSS classes in case of validation errors

## Preparing the options

A HTML `select` element requires a list of `option` child elements to represent
the things that the user can select from.

As in most real world use cases the list of options has to be built
at runtime, MVC Toolbox requires you to prepare the options in the controller
and store them in the model for rendering.

A single option is represented by the class `SelectOption`. The constructor
of this class requires you to specify a `value` and a `label`. This is
very similar to JSF's `SelectItem` class.

The following example shows how to create a list of options and store it in
the model:

```java
models.put("pageSizes", Arrays.asList(
    new SelectOption(10, "10 items"),
    new SelectOption(25, "25 items"),
    new SelectOption(50, "50 items")
));
```

The value of an option has the type `Object`. This allows you to use different
values like strings, integers, enums, etc. But please note that you should
only use values which JAX-RS can later bind to Java types. 

## Using the JSP tag

To render the select element, you will have to use `<t:select>` and one 
(more more) nested `<t:options>` tag. The `<t:options>` tag should refer to the 
`SelectOption` list using the `items` parameter.

```xml
<t:select name="pageSize">
  <t:options items="${pageSizes}"/>
</t:select>
```

This will render the following HTML fragment.

```html
<select name="pageSize">
  <option value="10">10 items</option>
  <option value="25">25 items</option>
  <option value="50">50 items</option>
</select>
```

If you render the select element this way, the browser will automatically 
select the first option in the list. But usually you will want to preselect 
one of the values yourself. You can do this by specifying the current value
with the `model` attribute like this.

```xml
<t:select name="pageSize" model="${currentPageSize}">
  <t:options items="${pageSizes}"/>
</t:select>
```

If `${currentPageSize}` evaluates to `25`, the following HTML is rendered:

```xml
<select name="pageSize">
  <option value="10">10</option>
  <option value="25" selected="selected">25</option>
  <option value="50">50</option>
</select>
```

Please note that the value referenced by the `model` attribute has to match
a `value` property of one of the `SelectOption` instances for the tag 
to work correctly. 

## Selecting multiple values

The `<t:select>` tags also supports to select multiple values instead of just
a single one. To do so you will have to:

* Add the standard HTML attribute `multiple="multiple"` to the tag
* Specify the size of the rendered list by setting the `size` attribute
* Refer to a collection of values instead of a single one with the `model` 
  attribute to represent the initial selection.

The following example shows an example which allows the user to select
a number of languages:

```xml
<t:select name="languages" model="${selectedLanguages}"
          multiple="multiple" size="5">
  <t:options items="${availableLanguages}"/>
</t:select>
```

## Validation

You can use the `errorClass` attribute to specify a CSS class that should be 
added if the `BindingResult` contains a binding or validation error for the 
corresponding parameter (`pageSize` in this case).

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
