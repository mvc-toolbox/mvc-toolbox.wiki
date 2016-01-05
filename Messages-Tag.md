The `<t:messages>` renders an unordered list containing all messages that has been queued for rendering using the [[Messages API]]. 

## Rendering all messages

In the simplest form you can simply add this to your page to render all messages:

```xml
<t:messages/>
```

If there are messages queued for rendering, the tag will render something like this:

```html
<ul>
  <li>Some info message</li>
  <li>Some warning message</li>
  <li>Some error message</li>
</ul>
```

Typically you will want to apply some CSS style classes depending of the severity of the rendered message. Therefore you can set `infoClass`, `warningClass` and `errorClass` to specify severity dependent styles.

```xml
<t:messages infoClass="info" warningClass="warning" errorClass="error"/>
```

The classes will be added to the `<li>` elements of the rendered list.

```html
<ul>
  <li class="info">Some info message</li>
  <li class="warning">Some warning message</li>
  <li class="error">Some error message</li>
</ul>
```

## Grouping mode

You can use the `grouping` parameter to enable grouping mode for the tag.

```xml
<t:messages grouping="true" infoClass="info" warningClass="warning" errorClass="error"/>
```

In this case the tag will render one `<ul>` for each severity and add the severity dependent styles to the `<ul>` instead of the `<li>`: 

 ```html
<ul class="info">
  <li>Some info message</li>
</ul>
<ul class="warning">
  <li>Some warning message</li>
</ul>
<ul class="error">
  <li>Some error message</li>
</ul>
```

