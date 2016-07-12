Add securityContext.xml

Default login page for authentication (auto-config="true")

Individual url pattern used to restrict access using use-expressions="true" and intercept-url

Secured order api

import securityContext.xml in applicationContext.xml using import tag

dependency : spring-security-web , spring-security-config , spring-security-core

Test 

http://localhost:8080/springfire/rest/order/

You will receive Status 401. Unauthorized.

To get authorized to access this api use basic authentication.

Click on the Tab available in the Postman client

username : admin
pasword : admin123

Click on the refresh headers

hit the api again.

