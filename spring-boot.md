Spring Boot - Actuator

```maven
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
</dependencies>
```

http://localhost:8080/metrics

Order Service Api

http://localhost:8080/order/

Attachment upload

Method : Post

API : http://localhost:8080/order/upload

Use Advance postman client

Leave Headers part (key,val) empty

Select Body tab

In the below input section give 
-> desc as key and value "Example" - type should be text
-> file as key and choose input type as File choose your file and do the post request


