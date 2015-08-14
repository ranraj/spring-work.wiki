Rest xml response has been implemented
Need to create model with xml elements annotation to publish the xml.
Taken xml model classes from XMLParser project. Refer below,

https://github.com/ranraj/CodeGodown/tree/master/java/XMLParser

Renamed the ObjectFactory class to OrderFactory.

@Autowire annotations were used to link the service class in the controller.

Order REST api url : http://localhost:8080/springfire/rest/order/

XMLParser has been written , to load xml file and parse it as collection of objects.
[XMLParser](springfire/src/main/java/com/ran/sample/spring/utils/XMLParser.java) annotated as @component
Spring bean defined to load xml file from class path as InputStream.