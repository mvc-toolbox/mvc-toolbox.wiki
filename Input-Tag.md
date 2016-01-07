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
