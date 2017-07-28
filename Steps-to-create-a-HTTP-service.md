# HTTP service
A maven based Spring Boot Web application.

## Steps to create a new HTTP service

1) The Spring Boot Web version should be 1.5.1.RELEASE or later.
2) The endpoints (controller actions) URI are not RESTful in nature.
3) Include the [tracer](https://github.com/egovernments/egov-services/tree/master/libraries/tracer#tracer) library for access to correlation id and logging of interactions with other
HTTP services and/or Kafka.
4) Refer to [folder-structure](https://github.com/egovernments/egov-services/wiki/Package-structure-for-projects) to understand the folder structure convention.  


## Endpoint URI conventions
* Create (POST) request "/<context-path>/<entity-name>/v<version-number>/_create"
* Update (PUT) request "/<context-path>/<entity-name>/v<version-number>/_update"
* Retrieval (GET) request "/<context-path>/<entity-name>/v<version-number>/_search"