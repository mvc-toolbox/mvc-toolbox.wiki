The `<t:checkbox>` tag renders a standard HTML checkbox. It offers the following features:

* Renders the initial checkbox state using a model property
* Sets the `value` attribute correctly so the parameter can be bound to a boolean
* Applies additional CSS class in case of validation errors

## Basic usage

When using the tag you should refer to a boolean model property using the `model` attribute:

```xml
<t:checkbox name="checkbox1" model="${someBooleanValue}"/>
```

If the expression `${someBooleanValue}` evaluates to `true`, the checkbox will be rendered as initially checked.

## Validation

You can use the `errorClass` attribute to specify a CSS class that should be added if the `BindingResult` contains a binding or validation error for the corresponding parameter.

```xml
<t:checkbox name="checkbox1" model="${someBooleanValue}" 
    errorClass="validation-error"/>
```

## Dynamic attributes

The tag is using JSP's *dynamic attributes* to implement something similar to JSF's pass-through attributes. This means that all other attributes you specify for the JSP tag will be rendered as attributes of the resulting `<input>` element.

So if you specify some arbitrary attribute like `data-foo` for the tag:

```xml
<t:checkbox name="checkbox1" model="${someBooleanValue}"
            data-foo="bar"/>
```

It will be passed though to the rendered HTML element:

```html
<checkbox name="checkbox1" checked="checked" value="true"
          data-foo="bar"/>
```

## Full usage example

Please refer to the documentation of the [[Input Tag]] for a full example of populating, rendering and validating forms. The same approach described there will work for `<t:checkbox>` as well.