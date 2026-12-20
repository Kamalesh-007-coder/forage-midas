# Midas Core

Backend for the **JPMorgan Chase Advanced Software Engineering** virtual experience on Forage. Midas Core receives financial transactions from Kafka, validates them, records them in a database, calls an external incentive API, and exposes user balances over REST.

## Tech stack
- Java 17
- Spring Boot 3.2.5
- Maven (wrapper included)
- Kafka and Spring Data JPA, added as the tasks progress

## Project structure
```
src/main/java/com/jpmc/midascore/
├── MidasCoreApplication.java   # entry point
├── component/                  # database helpers
├── entity/                     # JPA entities (UserRecord)
├── foundation/                 # Transaction and Balance models
└── repository/                 # Spring Data repositories
src/test/java/com/jpmc/midascore/  # task tests (TaskOne to TaskFive) and helpers
services/transaction-incentive-api.jar  # external incentive service used in later tasks
application.yml                 # app configuration, filled in during the tasks
```

## Running
```bash
./mvnw spring-boot:run          # macOS / Linux
mvnw.cmd spring-boot:run        # Windows
```

Start the incentive service when a task needs it:
```bash
java -jar services/transaction-incentive-api.jar
```

## Tests
```bash
./mvnw test -Dtest=TaskOneTests
```
Swap in `TaskTwoTests` through `TaskFiveTests` for later tasks.
