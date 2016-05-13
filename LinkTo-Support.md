Hardcoding URIs in a template can be awkward. The MVC Toolbox provides the [LinkTo][linkto] functionality to generate URIs from `@Path`, `@PathParam`, `@QueryParam` and `@MatrixParam` annotations. `LinkTo` can be used from a template but also provides a builder which can be used from Java code.

A controller method to build the URI for can be referenced in three ways:
 
* The symbolic name as specified with the [@LinkTarget][linktarget] annotation
* The simple classname and method name
* The fully qualified classname and method name (if the simple classname is ambiguous)

Note: You should use `@LinkTarget` only on one method if you have the same URI-template but multiple controller methods for different HTTP verbs. 

## Usage

#### Given following controller:

```
package de.chkal.mvctoolbox.showcase.linkto;

@Controller
@Path("linkto")
public class LinkToController {

    @GET
    @Path("target")
    @LinkTarget("some-target")
    public String target() {
        return "linkto.jsp";
    }

    @GET
    public String root() {
        return "linkto.jsp";
    }

    @GET
    @Path("path/{p1}/{p2}")
    public String pathParams(@PathParam("p1") String p1, @PathParam("p2") long p2) {
        return "linkto.jsp";
    }

    @GET
    @Path("query")
    public String queryParams(@QueryParam("q1") String q1, @QueryParam("q2") long q2) {
        return "linkto.jsp";
    }

    @GET
    @Path("matrix")
    public String matrixParams(@MatrixParam("m1") String m1, @MatrixParam("m2") long m2) {
        return "linkto.jsp";
    }

    @GET
    @Path("bean/{p}")
    public String beanParams(@BeanParam BeanParams params) {
        return "linkto.jsp";
    }

    static class BeanParams {

        @PathParam("p")
        private String p;

        @MatrixParam("m")
        private long m;

        @QueryParam("q")
        private String q;

    }

}
```

### Usage from a template

#### Using the @LinkTo annotation

    ${toolbox.linkTo.target('some-target')
    -> /mvc-toolbox-showcase/mvc/linkto/target

#### Using controller and method name

    ${toolbox.linkTo.method('LinkToController', 'root')}
    -> /mvc-toolbox-showcase/mvc/linkto
  
#### Using the fully qualified controller and method name

    ${toolbox.linkTo.method('de.chkal.mvctoolbox.showcase.linkto.LinkToController', 'root')}
    -> /mvc-toolbox-showcase/mvc/linkto

#### Using path parameters with the List syntax

    ${toolbox.linkTo.method('LinkToController', 'pathParams', [42, 'baz'])}
    -> /mvc-toolbox-showcase/mvc/linkto/path/42/baz

#### Using path parameters with the Map syntax

    ${toolbox.linkTo.method('LinkToController', 'pathParams', {'p1': 'baz', 'p2': 4711})}
    -> /mvc-toolbox-showcase/mvc/linkto/path/baz/4711

#### Using query parameters

    ${toolbox.linkTo.method('LinkToController', 'queryParams', {'q1': 'foo', 'q2': 42})}
    -> /mvc-toolbox-showcase/mvc/linkto/query?q1=foo&q2=42

#### Using matrix parameters

    ${toolbox.linkTo.method('LinkToController', 'matrixParams', {'m1': 'foo', 'm2': 42})}
    -> /mvc-toolbox-showcase/mvc/linkto/matrix;m1=foo;m2=42

#### Using bean parameters

    ${toolbox.linkTo.method('LinkToController', 'beanParams', {'p': 'foo', 'm': 42, 'q': 'bar'})}
    -> /mvc-toolbox-showcase/mvc/linkto/bean/foo;m=42?q=bar


### Usage from a controller

```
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