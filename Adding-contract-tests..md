⚠️ Work in progress ⚠️ 
# Steps to add contract testing
## Producer Side

#### 1) Add ```spring-cloud-starter-contract-verifier``` dependency in ```pom.xml```.

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-contract-verifier</artifactId>
	<version>1.0.3.RELEASE</version>
	<scope>test</scope>
</dependency>
```

#### 2) Add ```spring-cloud-contract-maven-plugin``` to ```pom.xml```.

```xml
<plugin>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-contract-maven-plugin</artifactId>
    <version>1.0.3.RELEASE</version>
    <extensions>true</extensions>
    <configuration>
        <baseClassForTests>org.egov.web.controller.CrnBase</baseClassForTests>
    </configuration>
</plugin>
```

#### 3) Create the stub definition for the endpoint.
All stub definitions should go in ```src/test/resources/contracts/``` directory. For example ```src/test/resources/contracts/shouldGenerateCrn.groovy```.
```groovy
package contracts

import org.springframework.cloud.contract.spec.Contract

Contract.make {
    request {
        method 'GET'
        url '/crn'
        headers {
            contentType('application/json')
        }
    }

    response {
        status 200
        body([
               value: '00056-2017-PD'
        ])
        headers {
            contentType('application/json')
        }
    }
}
```