# Jetty and CDI Example

This example demonstrates CDI ([Weld](https://docs.jboss.org/weld/reference/7.0.0.Final/en-US/html/)) on Jetty.

- Java 21
- Jetty 12.1.15 (Jakarta EE 11)
- Weld 7.0.0.Final (CDI 5)

## Run the application

From the repository root, install the parent POM, then run this example:

```bash
mvn clean install
cd jetty-maven-cdi
mvn clean package
mvn jetty:run
```

Open `http://localhost:8080/` to view the greeting. The Jetty Maven Plugin uses the Jetty 12.1 EE11 environment with CDI and JNDI modules enabled.

## CDI and JNDI configuration

The web application uses Jakarta Servlet and CDI APIs. The Jetty Maven Plugin enables the EE11 deployment, CDI, and JNDI modules; Weld Servlet is packaged with the WAR. The BeanManager reference and example greeting value are configured in the web descriptors and `WEB-INF/jetty-ee11-env.xml`.

See the [Jetty 12 documentation](https://jetty.org/docs/jetty/12/) and [Weld servlet-container integration guide](https://docs.jboss.org/weld/reference/7.0.0.Final/en-US/html/environments.html) for details.
