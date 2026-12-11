# Algo-Assist

Algo-Assist is a Spring Boot microservices backend for a coding practice and assessment platform. It supports user accounts and JWT authentication, a problem bank with hidden test cases, code execution through Judge0, submission history, and timed coding tests.

This repository contains the backend services only. There is no frontend included.

## Architecture

```mermaid
flowchart LR
    Client[Client] --> Gateway[API Gateway :8080]

    Gateway --> User[user-service :8081]
    Gateway --> Problem[problem-service :8082]
    Gateway --> Submission[submission-service :8083]
    Gateway --> Test[test-service :8084]

    Submission --> Judge0[Judge0 API]
    Submission -- problem-solved-topic --> Kafka[(Kafka)]
    Kafka --> User

    User --> Postgres[(PostgreSQL)]
    Problem --> Postgres
    Submission --> Postgres
    Test --> Postgres

    Gateway --> Redis[(Redis)]
    User --> Redis
    Problem --> Redis
    Submission --> Redis

    Test -. Feign .-> User
    Test -. Feign .-> Problem
    Submission -. Feign .-> Problem
```

## Services

| Service | Port | Responsibility |
| --- | ---: | --- |
| `api-gateway` | 8080 | Single entry point, JWT validation, rate limiting, request routing |
| `user-service` | 8081 | Registration, login, JWT issuing, user profile, solved-problem counters |
| `problem-service` | 8082 | Problem creation and browsing, test-case storage, Redis caching |
| `submission-service` | 8083 | Code execution via Judge0, submission history, Kafka events |
| `test-service` | 8084 | Timed coding tests, invitee validation, test state machine |

Supporting infrastructure:

| Component | Port | Purpose |
| --- | ---: | --- |
| PostgreSQL | 5432 | Shared database for all services |
| Redis | 6379 | Caching and gateway rate limiting |
| Kafka | 9092 | `problem-solved-topic` events from submissions to users |
| Judge0 | external | Code compilation and execution |

## Tech stack

- Java 21
- Spring Boot 4.1.0
- Spring Cloud Gateway (WebFlux)
- Spring Data JPA / Hibernate
- PostgreSQL
- Redis
- Apache Kafka
- OpenFeign
- JWT (JJWT 0.12.x)
- Bucket4j for Redis-backed rate limiting
- Maven

## Features

- User registration and login with BCrypt password hashing
- Stateless JWT authentication through the API gateway
- Role/tier-aware rate limiting for code execution (`FREE` = 2 requests/minute, `PREMIUM` = 20 requests/minute)
- Problem creation with hidden test cases stored as PostgreSQL `jsonb`
- Code execution and batch test evaluation through Judge0
- Submission history, cached in Redis
- First-time accepted submission publishes a Kafka event
- User solved counters update from Kafka events
- Timed tests with server-side expiry checks
- Feign-based service-to-service communication

## Prerequisites

- JDK 21
- Docker (for Kafka and Redis) or running Kafka and Redis instances
- PostgreSQL (local or managed)
- A Judge0 account through RapidAPI for code execution
- Git

Maven is optional because the project includes Maven Wrapper scripts. The wrapper files are committed without the executable bit, so use `sh mvnw` or run `chmod +x */mvnw` once.

## Environment variables

The services read configuration from environment variables. Create a `.env` file in the repository root for convenience, then export it in every terminal:

```bash
set -a
source .env
set +a
```

Example `.env`:

```dotenv
# PostgreSQL
# The JDBC URLs use sslmode=require. Use a PostgreSQL instance with SSL enabled,
# or remove ?sslmode=require from the service application.properties for local use.
DB_HOST=localhost
DB_PORT=5432
DB_NAME=algo_assist
DB_USERNAME=postgres
DB_PASSWORD=postgres

# JWT
# Must be at least 32 characters. Generate one with: openssl rand -base64 32
JWT_SECRET=replace-this-with-a-random-secret-at-least-32-characters
JWT_EXPIRATION_MS=86400000

# Gateway Redis (docker-compose Redis has no password)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_SSL=false

# Judge0 through RapidAPI
JUDGE0_API_URL=https://judge0-ce.p.rapidapi.com
JUDGE0_API_HOST=judge0-ce.p.rapidapi.com
JUDGE0_API_KEY=your-rapidapi-key

# Gateway downstream URLs
USER_SERVICE_URL=http://localhost:8081
PROBLEM_SERVICE_URL=http://localhost:8082
SUBMISSION_SERVICE_URL=http://localhost:8083
TEST_SERVICE_URL=http://localhost:8084
```

Variable reference:

| Variable | Used by | Notes |
| --- | --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD` | all four business services | Can all point to one database; Hibernate creates tables |
| `JWT_SECRET` | `user-service`, `api-gateway` | Must be identical in both services and at least 32 characters |
| `JWT_EXPIRATION_MS` | `user-service` | Example: `86400000` for 24 hours |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `REDIS_SSL` | `api-gateway` | `REDIS_PASSWORD` may be empty; `REDIS_SSL=false` for local Redis |
| `JUDGE0_API_URL`, `JUDGE0_API_HOST`, `JUDGE0_API_KEY` | `submission-service` | Required for run/submit |
| `USER_SERVICE_URL`, `PROBLEM_SERVICE_URL`, `SUBMISSION_SERVICE_URL`, `TEST_SERVICE_URL` | `api-gateway` | Default to localhost ports; set explicitly to avoid fallback issues |

Notes:

- `user-service` also loads a `.env` file automatically through `spring-dotenv` when it is started from its own directory.
- `submission-service` and `test-service` currently hardcode `problem-service.url=http://localhost:8082` and `user-service.url=http://localhost:8081` in their `application.properties`. Keep those services on those ports, or update the properties.
- Kafka bootstrap servers are hardcoded to `localhost:9092` in the producer and consumer configuration.
- `user-service`, `problem-service`, `submission-service`, and `test-service` use `localhost:6379` for Redis directly.

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/Pki03/Algo-Assist.git
cd Algo-Assist
```

### 2. Start Kafka and Redis

The included `docker-compose.yml` starts Kafka and Redis only. PostgreSQL is external.

```bash
docker compose up -d
docker compose ps
```

### 3. Prepare PostgreSQL

Create a database (the example uses `algo_assist`):

```bash
psql -U postgres -c "CREATE DATABASE algo_assist;"
```

All services can share this database. With `spring.jpa.hibernate.ddl-auto=update`, Hibernate creates the tables on startup.

If your local PostgreSQL does not have SSL enabled, remove `?sslmode=require` from the JDBC URL in the four service `application.properties` files, or use a managed PostgreSQL provider such as Neon or Supabase.

### 4. Configure environment variables

Create `.env` using the example above, then export it in each terminal:

```bash
set -a
source .env
set +a
```

### 5. Build all services

```bash
for d in user-service problem-service submission-service test-service api-gateway; do
  (cd "$d" && sh mvnw -q -DskipTests package)
done
```

If you prefer an executable wrapper:

```bash
chmod +x */mvnw
```

### 6. Run the services

Open one terminal per service. Export the environment variables first in every terminal.

Terminal 1 - user service:

```bash
set -a; source .env; set +a
cd user-service
sh mvnw spring-boot:run
```

Terminal 2 - problem service:

```bash
set -a; source .env; set +a
cd problem-service
sh mvnw spring-boot:run
```

Terminal 3 - submission service:

```bash
set -a; source .env; set +a
cd submission-service
sh mvnw spring-boot:run
```

Terminal 4 - test service:

```bash
set -a; source .env; set +a
cd test-service
sh mvnw spring-boot:run
```

Terminal 5 - API gateway:

```bash
set -a; source .env; set +a
cd api-gateway
sh mvnw spring-boot:run
```

You can also run the packaged JARs:

```bash
java -jar user-service/target/user-service-0.0.1-SNAPSHOT.jar
java -jar problem-service/target/problem-service-0.0.1-SNAPSHOT.jar
java -jar submission-service/target/submission-service-0.0.1-SNAPSHOT.jar
java -jar test-service/target/test-service-0.0.1-SNAPSHOT.jar
java -jar api-gateway/target/api-gateway-0.0.1-SNAPSHOT.jar
```

Start the services in any order, but the gateway is the only public entry point and should be reached at `http://localhost:8080`.

## API overview

All client requests go through the API gateway on port `8080`. Protected routes require:

```http
Authorization: Bearer <jwt-token>
```

| Method | Gateway path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/user-service/auth/register` | Public | Register a user |
| `POST` | `/api/v1/user-service/auth/login` | Public | Log in and receive a JWT |
| `GET` | `/api/v1/user-service/me` | JWT | Get the current user's profile |
| `GET` | `/api/v1/problem-service/problems` | Public | List problems |
| `GET` | `/api/v1/problem-service/problem/{id}` | Public | Get one problem with sample test cases |
| `POST` | `/api/v1/problem-service/create-problem` | JWT | Create a problem |
| `POST` | `/api/v1/submission-service/submit` | JWT + rate limit | Run against all hidden tests and save the submission |
| `POST` | `/api/v1/submission-service/run` | JWT + rate limit | Run against one custom input without saving |
| `GET` | `/api/v1/submission-service/user` | JWT | Get the current user's submission history |
| `GET` | `/api/v1/submission-service/user/problem/{problemId}` | JWT | Get the current user's history for one problem |
| `POST` | `/api/v1/test-service/tests` | JWT | Create a timed test |
| `POST` | `/api/v1/test-service/tests/{id}/start` | JWT | Start a test (invitee only) |
| `POST` | `/api/v1/test-service/tests/{id}/submit` | JWT | Submit a test (invitee only) |
| `GET` | `/api/v1/test-service/tests/created` | JWT | List tests created by the current user |
| `GET` | `/api/v1/test-service/tests/assigned` | JWT | List tests assigned to the current user |
| `GET` | `/api/v1/test-service/tests/{id}` | JWT | Get test details (creator or invitee) |

Internal service-to-service endpoints, called directly and not through the gateway:

| Method | Path | Used by |
| --- | --- | --- |
| `GET` | `/api/v1/user-service/internal/users/exists?email=...` | `test-service` |
| `GET` | `/api/v1/user-service/internal/users/get-id?email=...` | `test-service` |
| `GET` | `/api/v1/problem-service/internal/problem/{id}` | `submission-service`, `test-service` |

The gateway validates the JWT and forwards the user context as `X-User-Id`, `X-User-Name`, and `X-User-Tier` headers. If you call a service directly, you must set `X-User-Id` yourself.

## Example workflow

The examples use `jq` to extract the token. If you do not have `jq`, copy the token from the response manually.

### 1. Register

```bash
curl -s -X POST http://localhost:8080/api/v1/user-service/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "prateek",
    "email": "prateek@example.com",
    "password": "password123"
  }'
```

### 2. Log in and save the token

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/user-service/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "prateek@example.com",
    "password": "password123"
  }' | jq -r '.data.token')

echo "$TOKEN"
```

### 3. Get the current profile

```bash
curl -s http://localhost:8080/api/v1/user-service/me \
  -H "Authorization: Bearer $TOKEN"
```

### 4. Create a problem

```bash
curl -s -X POST http://localhost:8080/api/v1/problem-service/create-problem \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "A + B",
    "description": "Read two integers and print their sum.",
    "difficulty": "EASY",
    "timeLimitMs": 2000,
    "memoryLimitMb": 128,
    "testCases": [
      {"input": "2 3\n", "expectedOutput": "5\n"},
      {"input": "10 20\n", "expectedOutput": "30\n"}
    ]
  }'
```

### 5. Run code against a custom input

Judge0 language IDs are provided by the Judge0 instance. Common IDs include `71` for Python 3, `62` for Java, `54` for C++ (GCC), and `63` for JavaScript (Node).

```bash
curl -s -X POST http://localhost:8080/api/v1/submission-service/run \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "languageId": 71,
    "sourceCode": "a, b = map(int, input().split())\nprint(a + b)",
    "customInput": "2 3\n"
  }'
```

### 6. Submit code against all hidden test cases

```bash
curl -s -X POST http://localhost:8080/api/v1/submission-service/submit \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "problemId": 1,
    "languageId": 71,
    "sourceCode": "a, b = map(int, input().split())\nprint(a + b)"
  }'
```

### 7. View submission history

```bash
curl -s http://localhost:8080/api/v1/submission-service/user \
  -H "Authorization: Bearer $TOKEN"
```

### 8. Create a timed test

The invitee must already have an account, because `test-service` looks up the invitee's user ID by email.

```bash
curl -s -X POST http://localhost:8080/api/v1/test-service/tests \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Backend Screening Test",
    "inviteeEmail": "friend@example.com",
    "durationMinutes": 30,
    "problemIds": [1]
  }'
```

The invitee can then list assigned tests with `GET /api/v1/test-service/tests/assigned`, start one with `POST /api/v1/test-service/tests/{id}/start`, and submit with `POST /api/v1/test-service/tests/{id}/submit`.

## Request flow

1. The client sends a request to the API gateway.
2. The gateway validates the JWT on protected routes and injects user context headers.
3. The gateway routes the request to the correct service.
4. On `submit` and `run`, the gateway applies the Redis-backed rate limit before forwarding.
5. `submission-service` fetches the full problem and hidden test cases from `problem-service` through Feign.
6. `submission-service` sends a batch of submissions to Judge0, evaluates the verdict, and saves the submission.
7. If the submission is the user's first accepted solution for that problem, `submission-service` publishes a `problem-solved-topic` Kafka event.
8. `user-service` consumes the event and increments the user's easy, medium, or hard solved counter.

## Data model

The main tables are:

- `users` - account details, password hash, tier, solved counters
- `problems` - title, description, difficulty, limits, `jsonb` test cases
- `submissions` - user, problem, language, source code, verdict, time, memory
- `tests` and `test_problem_ids` - timed tests and their assigned problems

See [`Schema-design.pdf`](./Schema-design.pdf) for the original schema diagram.

Hibernate uses `ddl-auto=update`, so tables are created automatically on service startup. There are no migration scripts.

## Project structure

```text
Algo-Assist/
├── api-gateway/          # Spring Cloud Gateway, JWT filter, rate limiting
├── user-service/         # Auth, profiles, JWT issuing, Kafka consumer
├── problem-service/      # Problems and test cases
├── submission-service/   # Judge0 execution, submissions, Kafka producer
├── test-service/         # Timed tests and invitee workflow
├── docker-compose.yml    # Kafka and Redis
├── Schema-design.pdf     # Database schema diagram
└── README.md
```

Each service is an independent Maven project with its own `pom.xml`, `mvnw`, and `src` directory.

## Notes and limitations

- This is a backend-only project; no web or mobile client is included.
- `submission-service` requires valid Judge0/RapidAPI credentials for `run` and `submit`. Other endpoints work without Judge0.
- Rate limiting applies to submission execution routes: `FREE` users get 2 requests per minute and `PREMIUM` users get 20 requests per minute.
- The test service enforces a server-side timer and expiry, but score calculation is not implemented yet. `scoreAchieved` remains null and is marked as future work in the code.
- `problem-service` returns only the first two test cases on the public problem endpoint. The internal endpoint returns all test cases for grading.
- Kafka and Redis addresses are hardcoded to localhost in several services. Update the properties if you move those services.
- The repository does not include Dockerfiles for the Java services. Build and run them with Maven or run the packaged JARs.
- The Maven Wrapper files are committed as non-executable (`100644`). Use `sh mvnw` or `chmod +x */mvnw`.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| `Could not resolve placeholder 'REDIS_HOST'` or similar | Environment variables were not exported in that terminal. Run `set -a; source .env; set +a` before starting the service. |
| `401 Unauthorized` | Missing/expired token, malformed `Authorization: Bearer ...` header, or `JWT_SECRET` differs between `user-service` and `api-gateway`. |
| `429 Too Many Requests` | The per-user submission rate limit was reached. Wait for the minute window to refill or use a `PREMIUM` account. |
| Judge0 errors on run/submit | Check `JUDGE0_API_URL`, `JUDGE0_API_HOST`, and `JUDGE0_API_KEY`; confirm the RapidAPI subscription is active. |
| Database connection or SSL error | Verify the PostgreSQL host, port, database, username, and password. The default JDBC URLs require SSL; remove `sslmode=require` for a local non-SSL instance. |
| Kafka connection errors | Start Kafka with `docker compose up -d` and wait for the broker to become ready. Consumer/producer bootstrap servers are set to `localhost:9092`. |
| `permission denied: ./mvnw` | Use `sh mvnw ...` or run `chmod +x */mvnw` once. |
| `Address already in use` | Another process is using one of the service ports (8080-8084), Kafka (9092), Redis (6379), or PostgreSQL (5432). Stop it or change the port. |

## Related documentation

- [Spring Boot](https://spring.io/projects/spring-boot)
- [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)
- [Judge0](https://judge0.com/)
- [Bucket4j](https://bucket4j.com/)

This project is intended for educational and demonstration purposes.
