# Requirements

As MVC Toolbox depends on the MVC 1.0 API, it has the same requirements. To use MVC 1.0 with MVC Toolbox, you will need a container supporting the following JavaEE APIs:

* MVC 1.0
* JAX-RS 2.0
* CDI 1.2
* Bean Validation 1.1
* JSP 2.3

As the MVC 1.0 specification is not final yet, you have basically two options for using MVC 1.0 today:

* Use the latest snapshot build of Glassfish 4.1. You can download the latest bundle [here].(http://download.oracle.com/glassfish/4.1/nightly/)
* Use a Servlet container like Apache Tomcat and add the required dependencies yourself. You can have a look at the [MVC Toolbox Showcase](https://github.com/chkal/mvc-toolbox/tree/master/showcase) or the [TODO MVC sample app](https://github.com/chkal/todo-mvc/) to get started.