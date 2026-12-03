# Bartłomiej Miłosz

I build REST APIs with Java and Spring Boot and write SQL queries for Oracle Database. I study computer science part-time at PJATK in Warsaw and expect to graduate in June 2028. I’m looking for a software engineering internship or a junior developer role.

## [Event Seat Reservation API](https://github.com/bartlomiej-milosz/event-seat-reservation-api)

**Java 25 · Spring Boot 4 · Spring Data JPA · Hibernate · Oracle Database · SQL · Flyway · Docker Compose · Testcontainers**

I built a REST API for setting up venues and numbered seats, creating events, and checking seat availability. The Oracle schema already enforces seat reservation rules, while booking and cancellation endpoints are planned. The local demo uses six historic boxing bouts.

- **Double-booking protection in Oracle.** A function-based unique index allows only one active reservation per event seat. An integration test runs two concurrent SQL inserts for the same event seat and verifies that exactly one succeeds. [See the index](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/main/resources/db/migration/V1__create_reservation_schema.sql#L76-L81) · [Read the test](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/test/java/dev/bartlomiejmilosz/reservations/ReservationSchemaIT.java#L36-L72)
- **Transactional event creation.** The API assigns the venue's current seats to a new event in the same transaction. If the venue has no seats, it returns HTTP 422 and rolls back the event. [See the service](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/main/java/dev/bartlomiejmilosz/reservations/event/EventService.java#L36-L56) · [Read the integration test](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/test/java/dev/bartlomiejmilosz/reservations/CatalogApiIT.java#L64-L76)
- **Separate database users.** Flyway runs migrations as the schema owner. The application connects as a separate user with access to the application tables and no privileges to create schema objects. [Read the test](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/test/java/dev/bartlomiejmilosz/reservations/ReservationSchemaIT.java#L19-L34)

## Architecture background

As a self-employed residential architect, I work directly with clients to define project scope and document design changes.

## Availability & contact

I'm available to start full-time immediately and prefer hybrid work in Warsaw.

[bartlomiej.milosz@gmail.com](mailto:bartlomiej.milosz@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bartlomiej-milosz/)
