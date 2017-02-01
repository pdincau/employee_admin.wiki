# Workshop on microservices

This is the first lab for the worshop microservices.

## Create a simple java application to track our employees.

**Requirements**

* Java 8
* Maven 3
* git

The example code can be found [here](https://github.com/pdincau/employee_admin). It is a simple application written in java that exposes an api for creating and viewing all employees.The application is already complete and works with an in memory database but for this exercise we will start from scratch.

```sh
$ git clone https://github.com/pdincau/empmloyee_admin.git
$ cd employee_admin/
$ git checkout 01
```

## 1 Configuring our SpringBoot application (branch 02)##

Let's configure our java application to use SpringBoot and let's create the entry point class.

With your favourite IDE add ```pom.xml``` in the root of the directory. It should contain spring-boot as a dependency and the plugin we need to build our code as a fat jar:

```sh
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.xpeppers</groupId>
    <artifactId>employee_admin</artifactId>
    <version>1.0-SNAPSHOT</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.4.3.RELEASE</version>
    </parent>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    <properties>
        <java.version>1.8</java.version>
    </properties>


    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

Let's now add the main java class of our microservice. Create the file ```src/main/java/employee/Application.java```. It should look like this:

```sh
package employee;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

}
```

## 2 Add our first route (branch 03)##

Let's add a trivial controller to greet people. Create the file ```src/main/java/employee/GreetingsController.java``` and expose a route on index.

```sh
package employee;

import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.bind.annotation.RequestMapping;

@RestController
public class GreetingsController {

    @RequestMapping("/")
    public String index() {
        return "Welcome to the XPeppers Training on Microservices!";
    }

}
```

Now we can build our fat jar, run it and test it with a manual call.

```sh
mvn package
java -jar target/employee_admin-1.0-SNAPSHOT.jar
```

From a different shell (or from the browser) we can test it.

```sh
curl -v localhost:8080
* Rebuilt URL to: localhost:8080/
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET / HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.49.1
> Accept: */*
>
< HTTP/1.1 200
< Content-Type: text/plain;charset=UTF-8
< Content-Length: 50
< Date: Sat, 28 Jan 2017 19:05:04 GMT
<
* Connection #0 to host localhost left intact
Welcome to the XPeppers Training on Microservices!%
```

## 3 Add resource Employee, with its controller and repository (branch 04)##

We follow strictly the framework in this microservice. First of all we should add all the needed dependencies to our ```pom.xml```.

```sh
<dependencies>
...
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
    </dependency>
...
</dependencies>
```

Now we can add our model ```Employee.java``:

```sh
package employee;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy= GenerationType.AUTO)
    public Long id;

    public String name;

    public Employee() {}

    public Employee(String name) {
        this.name = name;
    }

}
```

and then we add the controller ```EmployeeController.java```:

```sh
package employee;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.Collection;

@RequestMapping("/employees")
@RestController
public class EmployeeController {

    private final EmployeeRepository repository;

    @Autowired
    public EmployeeController(EmployeeRepository repository) {
        this.repository = repository;
    }

    @RequestMapping(method = RequestMethod.GET)
    public Collection<Employee> all() {
        return repository.findAll();
    }

    @RequestMapping(method= RequestMethod.POST)
    public ResponseEntity<?> add(@RequestBody Employee input) {
        Employee result = repository.save(new Employee(input.name));
        HttpHeaders httpHeaders = new HttpHeaders();
        httpHeaders.setLocation(locationFor(result));

        return new ResponseEntity<>(null, httpHeaders, HttpStatus.CREATED);

    }

    private URI locationFor(Employee employee) {
        return ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}")
                .buildAndExpand(employee.id).toUri();
    }
}
```

and the repository ```EmployeeRepository.java```:

```sh
package employee;

import org.springframework.data.jpa.repository.JpaRepository;

public interface EmployeeRepository extends JpaRepository<Employee, Long> {

}
```

Let's create a new user:

```sh
curl -v -X POST -H "Content-Type: application/json" --data '{"name": "joe"}' localhost:8080/employees
Note: Unnecessary use of -X or --request, POST is already inferred.
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> POST /employees HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.49.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 15
>
* upload completely sent off: 15 out of 15 bytes
< HTTP/1.1 201
< Location: http://localhost:8080/employees/1
< Content-Length: 0
< Date: Sat, 28 Jan 2017 19:31:24 GMT
<
* Connection #0 to host localhost left intact
```

Let's recover the list of all users in the system.

```sh
curl -v localhost:8080/employees
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /employees HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.49.1
> Accept: */*
>
< HTTP/1.1 200
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sat, 28 Jan 2017 19:31:36 GMT
<
* Connection #0 to host localhost left intact
[{"id":1,"name":"joe"}]%
```

## 4 Expose the service on a custom port (branch 05)##

We want to control the port exposed by the system. We can achieve this by adding a configuration file ```src/main/resources/application.properties```:

```sh
server.port: 9000
```

## 5 Add new fields to Employee (branch 06)##

Adding the fields is so easy I won't add the code :)

You can test it as follows:

```sh
curl -v -X POST -H "Content-Type: application/json" --data '{"name": "joe", "surname": "black", "title": "ceo", "email": "joe@black.eu", "salary": "a lot of money"}' localhost:9000/employees
Note: Unnecessary use of -X or --request, POST is already inferred.
*   Trying ::1...
* Connected to localhost (::1) port 9000 (#0)
> POST /employees HTTP/1.1
> Host: localhost:9000
> User-Agent: curl/7.49.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 104
>
* upload completely sent off: 104 out of 104 bytes
< HTTP/1.1 201
< Location: http://localhost:9000/employees/1
< Content-Length: 0
< Date: Sat, 28 Jan 2017 19:43:14 GMT
<
* Connection #0 to host localhost left intact
```

## 6 Custom port passed using environment (branch 07)##

To pass a custom port you should modify the configuration file as follows:

```sh
server.port=${port:8080}
```

and run it as:

```sh
java -jar -Dport=9999 target/employee_admin-1.0-SNAPSHOT.jar
```

## 7 Notify other service of employee creation (branch 10)##

Let's notify the second service when we create a new employee. First of all add a dependency to make http requests:

```sh
        <dependency>
            <groupId>com.squareup.okhttp3</groupId>
            <artifactId>okhttp</artifactId>
            <version>3.6.0</version>
        </dependency>
```

Add the class ```HTTPClient``` to the project:

```sh
package employee;

import okhttp3.*;

import java.io.IOException;
import java.util.concurrent.TimeUnit;

import static okhttp3.Protocol.HTTP_1_1;

public class GoogleHttpClient {

    private static OkHttpClient client = new OkHttpClient.Builder()
            .connectTimeout(3, TimeUnit.SECONDS)
            .readTimeout(3, TimeUnit.SECONDS)
            .writeTimeout(3, TimeUnit.SECONDS)
            .build();

    private MediaType APPLICATION_JSON = MediaType.parse("application/json");

    public Response post(String url, String body) {
        Request request = new Request.Builder()
                .url(url)
                .post(RequestBody.create(APPLICATION_JSON, body))
                .build();

        return doRequest(request);
    }

    private Response doRequest(Request request) {
        try {
            return client
                    .newCall(request)
                    .execute();
        } catch (IOException e) {
            return new Response.Builder()
                    .request(request)
                    .protocol(HTTP_1_1)
                    .code(500)
                    .build();
        }
    }
}
``` 

Change your controller to use the client:

```sh
    @RequestMapping(method= RequestMethod.POST)
    public ResponseEntity<?> add(@RequestBody Employee input) {
        Employee employee = repository.save(input);
        notifyCreationOf(employee);
        HttpHeaders httpHeaders = new HttpHeaders();
        httpHeaders.setLocation(locationFor(employee));

        return new ResponseEntity<>(null, httpHeaders, HttpStatus.CREATED);

    }

    private void notifyCreationOf(Employee employee) {
        String json = "{\"name\": \"" + employee.name + "\", \"email\": \"" + employee.email+ "\"}";
        client.post(System.getenv("URL"), json);
    }
```

Now you must run it as follows:

```sh
URL=http://localhost:8081/people java -jar target/employee_admin-1.0-SNAPSHOT.jar
```

