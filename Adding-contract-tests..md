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
	    <packageWithBaseClasses>org.egov.contract</packageWithBaseClasses>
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

#### 4) Add ```ContractVerifierBase.java``` class

```java
package org.egov.contract;

import com.jayway.restassured.module.mockmvc.RestAssuredMockMvc;
import org.egov.domain.service.CrnGeneratorService;
import org.egov.web.controller.CrnController;
import org.junit.Before;
import org.junit.runner.RunWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.runners.MockitoJUnitRunner;

import static org.mockito.Mockito.when;


@RunWith(MockitoJUnitRunner.class)
public class ContractVerifierBase {

    @Mock
    CrnGeneratorService crnGeneratorService;

    @InjectMocks
    CrnController crnController;

    @Before
    public void setup() {
        when(crnGeneratorService.generate()).thenReturn("00056-2017-PD");
        RestAssuredMockMvc.standaloneSetup(crnController);
    }

}
```