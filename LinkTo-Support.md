Hardcoding URIs in a template can be awkward. The MVC Toolbox provides the [LinkTo][linkto] 
functionality to generate URIs from `@Path`, `@PathParam`, `@QueryParam` and `@MatrixParam` 
annotations. `LinkTo` can be used from a template but also provides a builder which can be 
used from Java code.

## Simple URLs without parameters

Given following controller:

```java
@Controller
@Path("linkto")
public class LinkToController {

    @GET
    @LinkTarget("some-target")
    public String root() {
        return "linkto.jsp";
    }

}
```

A controller method to build the URI for can be referenced in three different ways.

First you can use the [@LinkTarget][linktarget] annotation to define a symbolic name for a controller method. To do so just place the annotation on the controller method and specify the name in the value attribute as shown in the controller above.

Now you can generate the corresponding URI using a simple EL expression like this: 

```jsp
${toolbox.linkTo.target('some-target')}
<!-- /mvc-toolbox-showcase/mvc/linkto -->
```

**Note:** The same value of @LinkTarget can only used multiple times on different methods if these methods are using the same URI-template with different HTTP verbs.

But you don't have to use `@LinkTarget` to use the LinkTo feature. You can also reference a controller method with the simple class name of your controller and the method name:

```jsp
${toolbox.linkTo.method('LinkToController', 'root')}
<!-- /mvc-toolbox-showcase/mvc/linkto -->
```

Please note that this only works if the simple class name is not ambiguous. Otherwise you have to use the FQCN of your controller instead:

```jsp
${toolbox.linkTo.method('de.chkal.mvctoolbox.showcase.linkto.LinkToController', 'root')}
<!-- /mvc-toolbox-showcase/mvc/linkto -->
```

## Specifying parameters

The first section described how to link to controller methods without any parameters. But in real world application most controller methods will use parameters which you need to specify when creating the URI.

See the following controller as an example:

```java
@Controller
@Path("parameters")
public class ParameterController {

    @GET
    @Path("path/{p1}/{p2}")
    @LinkTarget("path-params")
    public String pathParams(@PathParam("p1") String p1, @PathParam("p2") long p2) {
        return "linkto.jsp";
    }

    @GET
    @Path("query")
    @LinkTarget("query-params")
    public String queryParams(@QueryParam("q1") String q1, @QueryParam("q2") long q2) {
        return "linkto.jsp";
    }

    @GET
    @Path("matrix")
    @LinkTarget("matrix-params")
    public String matrixParams(@MatrixParam("m1") String m1, @MatrixParam("m2") long m2) {
        return "linkto.jsp";
    }

    @GET
    @Path("bean/{p}")
    @LinkTarget("bean-params")
    public String beanParams(@BeanParam BeanParams params) {
        return "linkto.jsp";
    }

    static class BeanParams {

        @PathParam("p")
        private String p;

        @QueryParam("q")
        private String q;

        @MatrixParam("m")
        private long m;

    }

}
```

To set path parameters when building an URI, you have to provide a map containing the values for each parameter. Please note that you will have to set all path parameters because path parameters are required for the URI:

```jsp
${toolbox.linkTo.target('path-params', {'p1': 'baz', 'p2': 4711})}
<!-- /mvc-toolbox-showcase/mvc/parameters/path/baz/4711 -->
```

You can also set query parameter values using the same map:

```jsp
${toolbox.linkTo.target('query-params', {'q1': 'foo', 'q2': 42})}
<!-- /mvc-toolbox-showcase/mvc/parameters/query?q1=foo&q2=42 -->
```

And also matrix parameters:

```jsp
${toolbox.linkTo.target('matrix-params', {'m1': 'foo', 'm2': 42})}
<!-- /mvc-toolbox-showcase/mvc/parameters/matrix;m1=foo;m2=42 -->
```

The type of the parameter is automatically infered from the corresponding annotations on your controller. This means you can just specify the values by name and you don't have to care about the type of the parameter. This also works with `@BeanParam` parameters.

```jsp
${toolbox.linkTo.target('bean-params', {'p': 'foo', 'm': 42, 'q': 'bar'})}
<!-- /mvc-toolbox-showcase/mvc/parameters/bean/foo;m=42?q=bar -->
```

## Specifying parameters as lists

Sometimes you only need path-parameters with a given order. For convenience you can also use the following list syntax.

Given following controller:

```java
@Controller
@Path("list-params")
public class PathParameterController {

    @GET
    @Path("path/{p1}/{p2}")
    @LinkTarget("list-params")
    public String pathParams(@PathParam("p1") String p1, @PathParam("p2") long p2) {
        return "linkto.jsp";
    }

}
```

Instead of using the verbose map syntax, you can simply specify the path parameter values as a list:

```jsp
${toolbox.linkTo.target('list-params', [42, 'baz'])}
<!-- /mvc-toolbox-showcase/mvc/list-params/path/42/baz -->
```

**Note:** Please not that this syntax can only be used if there are only path parameters in the URI-template.

## Building URIs programmatically

Sometimes it might be necessary to build a URI programmatically. The MVC Toolbox provides a builder with a very similar API:

```java
@Controller
@Path("some-path")
public class SomeOtherController {

    @Inject
    private LinkTo linkTo;

    @GET
    public String root() {

        URI link1 = linkTo.builderFor("some-target")
            .param("foo", "bar")
            .param("baz", 42)
            .build();

        URI link2 = linkTo.builderFor("LinkToController", "root")
            .param("foo", "bar")
            .param("baz", 42)
            .build();

        URI link3 = linkTo.builderFor(LinkToController.class, "root")
            .param("foo", "bar")
            .param("baz", 42)
            .build();

        return "some-view.jsp";
    }

}
```

[linkto]: https://github.com/chkal/mvc-toolbox/blob/master/core/src/main/java/de/chkal/mvctoolbox/core/linkto/api/LinkTo.java
[linktarget]: https://github.com/chkal/mvc-toolbox/blob/master/core/src/main/java/de/chkal/mvctoolbox/core/linkto/api/LinkTarget.java