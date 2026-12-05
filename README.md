# Bartłomiej Miłosz

I study computer science part-time at PJATK in Warsaw and build REST APIs with Java, Spring Boot and SQL. I'm looking for a software engineering internship or a junior developer role. I'm available full-time and prefer hybrid work in Warsaw.

## [Event Seat Reservation API](https://github.com/bartlomiej-milosz/event-seat-reservation-api)

The API sets up venues and events and lists the numbered seats available for each event. An Oracle unique index keeps two reservations from holding the same seat at the same event. I tested it with two concurrent SQL inserts against an Oracle instance running in Testcontainers. [Database rule](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/main/resources/db/migration/V1__create_reservation_schema.sql#L76-L81) · [Integration test](https://github.com/bartlomiej-milosz/event-seat-reservation-api/blob/3df78c74e8a3bd6b329b8ae43be6307f034f40c3/src/test/java/dev/bartlomiejmilosz/reservations/ReservationSchemaIT.java#L36-L72)

## Technologies I use

- **Backend and databases** · Java, Spring Boot, Spring MVC, Spring Data JPA, Hibernate, SQL, Oracle Database, PostgreSQL, Flyway
- **Testing and builds** · JUnit, Mockito, Testcontainers, Maven, Git, GitHub Actions
- **Tools and scripting** · Docker Compose, Python, Bash. My [macOS dotfiles](https://github.com/bartlomiej-milosz/dotfiles) include a Python installer.

I'm currently studying Red Hat Enterprise Linux (RHEL) through Red Hat Academy. Alongside my studies, I work as a self-employed residential architect, agreeing on project scope with clients and documenting design changes.

[LinkedIn](https://www.linkedin.com/in/bartlomiej-milosz/) · [Email](mailto:bartlomiej.milosz@gmail.com)
