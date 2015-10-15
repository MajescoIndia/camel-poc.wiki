This Page will guide through different options for consuming a REST service using Camel

### Options :

1. Using `camel-http` component (uses Apache Http Client 3.0 Library)
2. Using `camel-http4` component (uses Apache Http Client 4.0 Library)
3. Using `camel-cxfrs` component
4. Using `camel-jetty` component

## Using camel-http

add below dependency: 



     <dependency>
            <groupId>org.apache.camel</groupId>
            <artifactId>camel-http</artifactId>
            <version>${camel.version}</version>
            <exclusions>
                <exclusion>
                    <groupId>org.apache.geronimo.specs</groupId>
                    <artifactId>geronimo-servlet_3.0_spec</artifactId>
                </exclusion>
            </exclusions>
        </dependency>

 `geronimo-servlet_3.0_spec` dependency causes issue due to transitive dependency and version conflict of servlet api . hence its excluded.
 