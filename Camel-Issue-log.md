## Why is my "in message body" empty?




       from("timer:callRestService?delay=10000")
                .to("http://localhost:8080/rest-server/cxf/rest/user/get")
                .log(LoggingLevel.INFO, "${body}")
                .setHeader(Exchange.HTTP_METHOD, simple("POST"))
                .setHeader(Exchange.CONTENT_TYPE, simple("application/json"))
                .to("http://localhost:8080/rest-server/cxf/rest/user/save");


In above example route once you access the message body, the body gets empty. This happens with types that are streaming based, such as java.util.InputStream or Http Response. so once you read the message body in your log (Line No. 3) message body gets empty.
    To avoid this we can enable [Stream Caching](http://camel.apache.org/stream-caching.html).



       from("timer:callRestService?delay=10000")
               .streamCaching() ...       
