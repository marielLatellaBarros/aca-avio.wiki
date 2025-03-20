# UUID vs ID
- An auto-generated database ID is a simple and quick solution to identifying a resource. However, this option might expose system details (sequential) and is tightly coupled to the database schema which could limit flexibility.
- A random UUID might be slightly slower to index but offers more security (harder to guess what the next resource could be) and is decoupled from the REST layer.
Generating a random UUID is simple and quick, so for this application a random UUID is preferred to identify a resource outside of the boundaries of the application, having security in mind.

# DateTime
- The date and time format is the ISO8601 standard.
https://www.ionos.com/digitalguide/websites/web-development/iso-8601/ 

# ICAO - IATA codes
These codes are externally provided. A service could use a client to fetch this data and build its own domain. For this exercise this data is simply represented as enums and the service call is mocked.


# Application monitoring
- To monitor the health of the application Spring Actuator/ Micrometer could be introduced (or any other tool that supports application monitoring).

# Database migrations
- To manage the database schema, liquibase or flyway could be introduced.

# Validations
- Due to the simplicity of the model the validations take place in the REST layer, leveraging the capabilities of the Spring Boot framework (fail fast). 
- In more complex domains, where there could be different entry points (REST, events...) validations could be moved to a different module to ensure there is one source of truth and avoid duplication (e.g.: https://www.tripled.io/08/10/2022/VocabularyValidation/)

# Modelling domain properties
- Business vocabulary is rich. When treating a property as a simple String (e.g.: String name) we might be removing important information from it (a "name" in the context of business A could allow to have whitespaces while a name in the context of business B maybe not). Modelling primitives as specific types enriches the concept and encapsulates its business logic.

# Time constraints
If time would allow, the following additions could be made to the project:
- Composite validation: To improve the user experience, if several validations would fail for different reasons it'd add more value to the user to have the reasons (and how to recover) in one response. Currently these are tackled one by one.
- Integration tests: The application shows integration tests where the service layer and repository are tested together. However, it is good practice to have at least one test that integrates the end-to-end flow.
- Because the domain is so small a straight forward rest-service-domain structure should be sufficient to separate concerns. In a more complex application, a service would orchestrate between the rest layer, other services/ repositories... and eventually delegate to a domain service/ use case in the domain to execute domain logic.
- Spring Data JPA Specification: this interface allows to specify criteria to execute queries with operators (like, equals, ...) against the database. This logic resides in the service layer and could be extracted to its own class.

