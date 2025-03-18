**Evaluation**
- Requirements met
- Code quality => tests
- Usability


**Goal**
To develop a RESTful API for managing an airline flight schedules.

**Domain**
Airline flight schedule management

**Model**
Flight
- ID: auto-generated, unique, required
- Flight number: String (e.g.: "AA101"), required
- Departure: String (this is the ICAO airport code, e.g.: "EBBR"), required
- Destination: String (this is the ICAO airport code, e.g.: "LIRF"), required
- Departure time: dateAndTime (Instant?), required
- Arrival time: dateAndTime (instant?), required

**Functional requirements**
- [ ] Schedule a flight
- [ ] Retrieve all scheduled flights
- [ ] Retrieve flight detail
- [ ] Cancel a flight
- [ ] Search flight => search criteria (e.g. departure airport is EBBR, departure date is January 1st 2025)


**Technical requirements**
API
- [ ] RESTful
- [ ] Spring Boot 
- [ ] Validation: 
    - [ ] All fields are required 
    - [ ] All fields are logically validated => Error handling 404 Bad request (e.g.: departure time before arrival time)
- [ ] Error handling: 
    - [ ] HTTP status code + error message (e.g.: 404 Not Found for non-existing resource, 404 Bad request for validation errors...)
- [ ] Swagger UI 

Persistence

- [ ] Relational database (H2, MYSQL, PostgresSQL)
- [ ] JPA/ Hibernate

**Out of scope:**

- Authentication