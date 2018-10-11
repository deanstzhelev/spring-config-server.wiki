Welcome to the spring-cloud-config-server wiki!

# 1. Spring cloud config server with Spring boot app
[Spring Initializr](https://photos.google.com/photo/AF1QipOQN7GoR9YpIej_UC3AWEAgf0UGyWZrtoZq-24o)

# 2. Set up Config Server
You’ll first need a Config Service to act as a sort of intermediary between your Spring applications and a typically version-controlled repository of configuration files. You can use Spring Cloud’s @EnableConfigServer to standup a config server that other applications can talk to. This is a regular Spring Boot application with one annotation added to enable the config server.
```
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {

	public static void main(String[] args) {
		SpringApplication.run(ConfigServerApplication.class, args);
	}
}
```
# 3. Bootstrap configuration
Create bootstrap.yml in your resource dir of the project
### Git SSH Configuration:
```
spring:
  cloud:
    config:
      server:
        git:
          uri: git@github.com:../repo.git
        bootstrap: true
  application
    name: config-server 
server:
  port: 9090
```
### HTTP basic authentication
bootstrap.yml :
```
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/../repo.git
          username: {git_username}
          password: {git_password}
        bootstrap: true
  application
    name: config-server
server:
  port: 9090
```

### Using sub folders in git repo
Every repository can also optionally store config files in sub-directories, and patterns to search for those directories can be specified as searchPaths. The following example shows a config file at the top level:
```
spring:
  cloud:
    config:
      server:
        git:
          uri: git@github.com:deanstzhelev/config-server-test.git
          search-paths: {application}
        bootstrap: true
  application:
    name: config-server
server:
  port: 9090
```
{application} is wildcard and written like that it will search on top level and in directory with the application name ({application} comes from spring.application.name)

### Set up local repo
 - Create 'config' directory in the root of your project
 - Populate with config files
 - bootstrap.yml:
```
spring:
  cloud:
    config:
      server:
        native:
          search-locations: file:./config
        bootstrap: true
      name: config-server
  profiles:
    active: native
server:
  port: 9090
```
file:./config points to our newly created directory. If left empty the default value of the search-locations is identical to a local Spring Boot application (that is, [classpath:/, classpath:/config, file:./, file:./config])
 
# 4. Docker up
### Dockerfile 
Create Dockerfile in the root dir of your project
```
FROM openjdk:9-jdk

ADD build/libs/config-server-*.jar /home/config-server.jar

CMD ["-jar", "home/config-server.jar"]

EXPOSE 9090
```
Then run build command to create the image
```
docker build --file=Dockerfile --tag=config-service-new:latest --rm=true .
```
### docker-compose.yml
Create docker-compose.yml in the root dir of your project
```
version: '3'
services:
  config-server-new:
    build: .
    ports:
      - "9090:9090"
```
### SSH Configuration with docker
To have ssh connection from docker you would need to enable use of a ssh git configuration :
   - Go inside the container: docker-compose exec config-server sh
   - Generate keys: ssh-keygen
   - Copy the content public key in /root/.ssh/id_rsa.pub to remote git repo (for example in github settings)
   - Test the ssh connection: ssh -T git@github.com
   - Reply yes to add the git repo host to the list of known hosts:
```
The authenticity of host 'github.com (192.30.253.112)' can't be established.
Are you sure you want to continue connecting (yes/no)? 
```
Then, in order not to lose our setup every time we recreate or update the container, we can mount the /root/.ssh/ folder to a docker volume
The final docker-compose should look like this :
```
version: '3'
services:
  config-server:
    build: .
    ports:
      - "9090:9090"
    volumes:
    - ./ssh/:/root/.ssh/
    environment:
     - SPRING_PROFILES_ACTIVE=docker,native
     - SPRING_CLOUD_CONFIG_SERVER_GIT_URI=git@github.com:../repo.git
```
# Run the client app
To set up an application that is using config server you need to set up the bootstrap.yml:
```
spring :
  application:
    name: employee-search
  cloud:
    config:
      uri: http://192.168.99.100:9090/

server:
  port: 8081

management:
  endpoints:
    web:
      exposure:
        include: '*'
```
spring.application.name is used for the {application} wildcard
spring.cloud.config.uri is the address of the config server
management.endpoints.web.exposure.include: '*' is set in order to activate refresh and other useful endpoints

[Sample Client App](https://github.com/deanstzhelev/spring-config-client-employee)

### Refresh yo self
In order to refresh a given property you'll need to set @RefreshScope annotation to your Controller
```
@RestController
@RefreshScope
public class EmployeeSearchController {

    @Value("${employee}")
    private String employee;

    @GetMapping
    public String getEmployee() {
        return employee;
    }
}
```
to refresh just hit the refresh url of the client app with this command - 
```
curl -X POST http://192.168.99.100:8081/actuator/refresh
```
after you hit it, if there are changed properties they'll show up like that :
```
["employee"]
```


# TODOs
## set up working multiple repo config server 
```
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/spring-cloud-samples/config-repo
          repos:
            development:
              pattern:
                - '*/development'
                - '*/staging'
              uri: https://github.com/development/config-repo
            staging:
              pattern:
                - '*/qa'
                - '*/production'
              uri: https://github.com/staging/config-repo
```
this is an example from the official spring cloud site and it is not working when run locally and through docker (for docker impl, the problem seems to be that the bootstrap.yml/properties is not being taken into consideration, only the passed env from docker-compose file)

## setting up sub folder structure when using docker
again this is connected to the bootstrap.yml/properties not being used when put in docker

## working encrypt/decrypt
[Encrypt/Decrypt](https://cloud.spring.io/spring-cloud-config/multi/multi__spring_cloud_config_server.html#_encryption_and_decryption)


### Sources
[Sources](https://github.com/deanstzhelev/spring-config-server/wiki/Sources)