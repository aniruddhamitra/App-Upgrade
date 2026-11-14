# Java Examples

This repository contains simple Java examples targeting Java 21.

The `jetty-maven-cdi` example uses Java 21, Apache Maven 3.9.6 or newer, Eclipse Jetty 12.1.15, and Weld 7.0.0.Final (CDI 5).

The root POM installs the parent artifact; the example is a separate Maven project. From the repository root, install the parent and run the web example:

1. `mvn clean install`
2. `cd jetty-maven-cdi`
3. `mvn clean package`
4. `mvn jetty:run`

Open `http://localhost:8080/` to view the greeting.
