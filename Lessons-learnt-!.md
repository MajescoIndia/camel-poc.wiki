## Why is my "in message body" empty?




       from("timer:callRestService?delay=10000")
                .to("http://localhost:8080/rest-server/cxf/rest/user/get")
                .log(LoggingLevel.INFO, "${body}")
                .setHeader(Exchange.HTTP_METHOD, simple("POST"))
                .setHeader(Exchange.CONTENT_TYPE, simple("application/json"))
                .to("http://localhost:8080/rest-server/cxf/rest/user/save");


In above example route once we access the message body, the body gets empty. This happens with types that are streaming based, such as java.util.InputStream or Http Response. so once we read the message body in the log (Line No. 3) message body gets empty.
    To avoid this we can enable [Stream Caching](http://camel.apache.org/stream-caching.html).



       from("timer:callRestService?delay=10000")
               .streamCaching() ...       





## How to Start Camel Context Programmatically (without Spring xml) ?



     @Bean
     public CamelContext camel() throws Exception{   
        CamelContext camelContext = new DefaultCamelContext();    
        camelContext.addRoutes(new net.krg.kneip.routing.Routes());
        camelContext.start();
        return camelContext;      
     }