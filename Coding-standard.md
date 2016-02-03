# Developers guide

## Java Coding standard

### Naming Convention -
* choose meaningful names for classes, variables, method names and packages.
* Follow a some pattern in naming similar set of Classes / Method. e.g. For all service classes - ____Service, For all Camel RouteBuilders - ____Route,  ____Controller, ____Processor

### Review Checklist

Make sure to follow below guide  lines before you commit your codes.
* Write package level, class level and method level java-docs for every class/package/method. This should not take much time when we make a standard practice.
* Do not use SYSOUTs in any class. Instead use logger with a justified logging level.
* When you are handling exception, make sure to log the complete error(do not use ex.getMessage()). it would be easier to debug from complete stacktrace of the error.





          catch(Exception ex) {
                  logger.error(ex);  // Don't use logger.error(ex.getMessage())
* When you are throwing a custom exception from catch, propagate the exception to the caller. Use ***public Exception(String message, Throwable cause)*** constructor instead of ***public Exception(String message)***
* Try to make methods and method parameters final when ever possible.
* Remove unused import statements.
* Maintain a standard import order. I would suggest :



        java.*
        javax.*
        org.*
        com.*
        com.majesco.* // Internal apis

        static imorts
you can tweak your IDE to do that for you automatically. More info here : Eclipse - http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fpreferences%2Fjava%2Fcodestyle%2Fref-preferences-organize-imports.htm
* We can use apache-commons libraries for null checking / empty checking and other utilities aswell. For example :



         instead of :
         if(string != null && !string.equals("")) 
         
         better to use 
         if(string != null && string.length() != 0)

         Even better to use
         org.apache.commons.lang.StringUtils.isNotBlank(string)
Those libraries are well matured and optimized.
