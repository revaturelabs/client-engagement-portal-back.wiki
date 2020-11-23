In order to start Spring security, you will need three dependencies (They should be in the pom.xml:
* [https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-security](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-security)
* [https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-resource-server](https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-resource-server)
* [https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-jose](https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-jose)

### Configuration
Add Application.yml into src/main/resources to point to your Cognito User Pool: 
> spring:
>   security:
>     oauth2:
>       resourceserver:
>         jwt:
>           issuer-uri: https://cognito-idp.us-east-1.amazonaws.com/us-east-1_Pk26nmN30


Note : You can get jwk issuer-uri from https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json


You will need to override the default configuration to allow Cross-Origin and to authorize every request that comes in (apart from what is on the whitelist) (See com.engagement.util.SecurityConfigurer.java to see how this was done)


