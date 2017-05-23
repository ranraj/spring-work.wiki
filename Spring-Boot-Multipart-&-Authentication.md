Repo: https://github.com/ranraj/spring-work 
Branch: REL-thym-impl

Checkout the code from the above repo and switch to the specified branch (REL-boot-impl)

 `git checkout REL-thym-impl`

Do maven spring boot run by executing following command,

`mvn spring-boot:run`

Pre-Condition : Install advance postman client

How to Test?

**Api authendication**

Authenticate the api before accessing the api , refer below screen shot. 
![](http://ranraj.github.io/images/wiki/spring-boot_spring_fire/1_auth.png)

**Check the headers parameter**
No Header parameter required. The one available is auto populated from the basic authentication
![](http://ranraj.github.io/images/wiki/spring-boot_spring_fire/2_no_headers.png)

**Upload document**
Parameter file and desc must be passed to access the api
![](http://ranraj.github.io/images/wiki/spring-boot_spring_fire/Uploading_doc.png)

Document has been uploaded message indict the successful status message.

**Verification**
Test the uploaded file saved in the server location
![](http://ranraj.github.io/images/wiki/spring-boot_spring_fire/uploaded_to_server_location.png)

Upload PDF to test different file format![](http://ranraj.github.io/images/wiki/spring-boot_spring_fire/PDF_upload.png)

