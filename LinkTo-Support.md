Hardcoding URIs in a template can be awkward. The MVC Toolbox provides the [LinkTo][linkto] functionality to generate URIs from `@Path`, `@PathParam`, `@QueryParam` and `@MatrixParam` annotations. `LinkTo` can be used from a template but also provides a builder which can be used from Java code.

## Linking to simple controller methods

Given following controller:

    @Controller
    @Path("linkto")
    public class LinkToController {

        @GET
        @LinkTarget("some-target")
        public String root() {
            return "linkto.jsp";
        }

    }

A controller method to build the URI for can be referenced in three ways:

### Using the symbolic name as specified with the [@LinkTarget][linktarget] annotation

    ${toolbox.linkTo.target('some-target')}
    -> /mvc-toolbox-showcase/mvc/linkto

**Note:** The same value of @LinkTarget can only used multiple times on different methods if these methods are using the same URI-template with different HTTP verbs.

### Using the simple classname and method name

    ${toolbox.linkTo.method('LinkToController', 'root')}
    -> /mvc-toolbox-showcase/mvc/linkto

### Using the fully qualified classname and method name (if the simple classname is ambiguous)

    ${toolbox.linkTo.method('de.chkal.mvctoolbox.showcase.linkto.LinkToController', 'root')}
    -> /mvc-toolbox-showcase/mvc/linkto

## Specifying parameters

Given following controller:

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

### Using path parameters

    ${toolbox.linkTo.target('path-params', {'p1': 'baz', 'p2': 4711})}
    -> /mvc-toolbox-showcase/mvc/parameters/path/baz/4711

### Using query parameters

    ${toolbox.linkTo.target('query-params', {'q1': 'foo', 'q2': 42})}
    -> /mvc-toolbox-showcase/mvc/parameters/query?q1=foo&q2=42

### Using matrix parameters

    ${toolbox.linkTo.target('matrix-params', {'m1': 'foo', 'm2': 42})}
    -> /mvc-toolbox-showcase/mvc/parameters/matrix;m1=foo;m2=42

### Using bean parameters

    ${toolbox.linkTo.target('bean-params', {'p': 'foo', 'm': 42, 'q': 'bar'})}
    -> /mvc-toolbox-showcase/mvc/parameters/bean/foo;m=42?q=bar

## Specifying parameters as lists

Sometimes you only need path-parameters with a given order. For convenience you can also use following list syntax.

Given following controller:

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

### Using the list syntax

    ${toolbox.linkTo.target('list-params', [42, 'baz'])}
    -> /mvc-toolbox-showcase/mvc/list-params/path/42/baz

## Building URIs programmatically

Sometimes it might be necessary to build a URI programmatically. The MVC Toolbox provides a builder with the same API:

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

 [linkto]: https://github.com/chkal/mvc-toolbox/blob/master/core/src/main/java/de/chkal/mvctoolbox/core/linkto/api/LinkTo.java
 [linktarget]: https://github.com/chkal/mvc-toolbox/blob/master/core/src/main/java/de/chkal/mvctoolbox/core/linkto/api/LinkTarget.java