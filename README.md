# Bartłomiej Miłosz

I study computer science part-time at PJATK in Warsaw and build REST APIs with Java and Spring Boot. I'm looking for a software engineering internship or a junior developer role, with a focus on Java backend development. I expect to graduate in June 2028.

As a self-employed residential architect, I work directly with clients to define project scope and document design changes.

## [Event Seat Reservation API](https://github.com/bartlomiej-milosz/event-seat-reservation-api)

**Java 25 · Spring Boot · Oracle · SQL · Flyway · Docker Compose · Testcontainers**

I'm building a REST API for setting up venues and numbered seats, creating events, and checking which seats are available. The local demo uses six historic boxing bouts.

When an event is created, the API assigns the venue's current seats to that event in the same database transaction. If the venue has no seats, the API returns HTTP 422 and rolls back the event. An integration test sends the HTTP request and checks in Oracle that no event was saved. [See the service](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/main/java/dev/bartlomiejmilosz/reservations/event/EventService.java#L36-L56) · [Read the integration test](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/test/java/dev/bartlomiejmilosz/reservations/CatalogApiIT.java#L64-L76)

## Availability & contact

I'm available to start full-time immediately and prefer hybrid work in Warsaw.

[bartlomiej.milosz@gmail.com](mailto:bartlomiej.milosz@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bartlomiej-milosz/)
