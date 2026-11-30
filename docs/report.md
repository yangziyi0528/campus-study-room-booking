# Nanjing University of Information Science and Technology

**Assignment:** Team Assignment 2    **Course:** Software Development Tools
**Verification date:** 2026-11-29    **Status:** Technical verification complete
**Team roster:** Yang Ziyi, Zhang Yixin, Liao Ruoqi

---

# Campus Study Room Booking System

[Team repository](https://github.com/yangziyi0528/campus-study-room-booking) · [Release v0.1.0](https://github.com/yangziyi0528/campus-study-room-booking/releases/tag/v0.1.0) · [Project board](https://github.com/users/yangziyi0528/projects/1)

## 1. Abstract

The system lets students find available study rooms, reserve a time, view their bookings, and cancel a reservation from a command-line client. A Kotlin and Spring Boot service validates requests and uses H2 transactions to prevent two students from booking the same room at the same time. GitHub Actions runs the quality checks and publishes the server JAR and CLI ZIP from a version tag.

| Automated tests | Downloaded release checks | H2 rows scanned |
| --- | --- | --- |
| **13 passed** across the domain, HTTP API, and CLI | **10 passed** against the published JAR and ZIP | **50,001 to 126** for the same availability query |

## Project overview

![Study room booking project overview with the CLI-to-database flow, booking conflicts, query benchmark, and release results](report-assets/Study_Room_Project_Overview.png)

*Project overview. The booking timeline compares overlapping and adjacent intervals, alongside the measured availability query results.*

## 2. Scope and toolchain decisions

Students reserve a whole room between 08:00 and 22:00 in Asia/Shanghai time. The room list shows each room's capacity so students can choose a room before requesting a slot. A reservation starts in the future and uses whole-minute boundaries.

The server binds to `127.0.0.1` by default. The CLI supplies a fictional student identifier, and cancellation checks the booking against that identifier. A campus deployment would derive the student ID from an authenticated session and enforce ownership on the server.

| Component | Decision and rationale |
| --- | --- |
| Service | Kotlin and Spring Boot provide typed request models, HTTP validation and error handling, and transaction management. |
| Storage | File-backed H2 exercises SQL transactions and preserves reservations after restart. It also keeps the prototype runnable on one computer. |
| Client | Picocli gives each operation a subcommand with typed options. The Java HTTP client has explicit connection and request timeouts. |
| Build | Gradle Wrapper 8.14.3 and dependency locks keep tool and dependency versions consistent across checkouts. The build targets Java 17. |
| Quality | JUnit exercises domain, HTTP, and CLI behavior. Detekt runs in the same build on developer machines and GitHub Actions. |

### 2.1 User workflow and acceptance criteria

The main scenario starts with students choosing a room and date. They can check whether the required time fits inside a free interval, reserve it, and check the resulting entry in their booking history. Cancelling that entry should free the interval for another student and keep the original booking ID visible in the history. The return of the same ID matters because the CLI uses it to identify the booking on later requests.

An availability response describes the current state of the room. A booking request checks that state again inside the database transaction because another student may reserve the interval in between. The client can display a conflict and let the student choose a new time. The report evaluates this workflow through the HTTP integration suite and separately through commands run against the packaged application.

## 3. Service design and booking behavior

The contract module gives the CLI and service the same Kotlin request and response types. The CLI sends those requests as JSON, and the Spring Boot service applies the booking rules before the repository reads or writes H2. The HTTP integration tests run the service on a random port with an isolated in-memory database.

```mermaid
flowchart LR
    C[CLI client] -->|HTTP and JSON| S[REST service]
    S -->|JDBC| H[(H2 database)]
    C -.-> M[Shared contract]
    S -.-> M
```

*System architecture. Dashed arrows show the shared model dependency.*

### 3.1 REST contract

All endpoints use the `/api/v1` prefix. Date inputs use `YYYY-MM-DD`, and reservations use ISO local date-times. Error responses include a stable code and an English message. See the [API reference](https://github.com/yangziyi0528/campus-study-room-booking/blob/v0.1.0/docs/api.md) for request details.

| REST operation | Behavior and status |
| --- | --- |
| `GET /api/v1/rooms` | 200 with room identifiers, names, and capacities. |
| `GET /api/v1/rooms/{roomId}/availability` | 200 with available intervals for the requested date. |
| `POST /api/v1/bookings` | 201 with the stored booking. Overlap returns 409. |
| `GET /api/v1/bookings` | 200 with the student’s active and cancelled bookings. |
| `DELETE /api/v1/bookings/{id}` | 200 with the cancelled booking. A missing booking or mismatched student returns 404. |

### 3.2 Transaction and error handling

The service returns 400 for invalid dates, hours, or identifiers. For a valid booking request, the repository locks the selected room row with `SELECT FOR UPDATE`, checks active bookings, and inserts the reservation in the same transaction. The lock makes requests for one room take turns. Requests for other rooms take separate row locks.

A booking uses a half-open time interval. An existing 09:00–10:00 reservation blocks 09:30–10:30 and allows a booking starting at 10:00. Cancellation changes the status to `CANCELLED` and frees the slot while keeping it in the student's history.

To find free slots, the service begins at opening time or the next whole minute, whichever is later. It walks active reservations in start-time order and reports gaps up to closing time. H2 separately enforces that a saved interval ends after it starts and stays within one calendar day.

### 3.3 Reproduce the service and client

On Windows, run `.\gradlew.bat clean build`. Run `java -jar` with the server JAR in `server/build/libs`. Extract the ZIP in `cli/build/distributions` and run `.\study-room.bat rooms` from its `bin` directory. The [repository README](https://github.com/yangziyi0528/campus-study-room-booking#readme) gives full commands and booking examples.

### 3.4 Storage constraints and conflict resolution

The schema uses a room ID as the primary key of the room record and a UUID as the primary key of a booking. The booking's room ID is a foreign key. The same room can therefore have many bookings, each with its own time range and state. The database constrains status to `ACTIVE` or `CANCELLED`, and it rejects end times at or before the start. The service applies additional rules for campus hours, whole-minute times, and future starts before opening the write transaction.

| Storage operation | Selection or update | Design consequence |
| --- | --- | --- |
| Find active bookings | Filter by room, status, and the start-time bounds of the selected day. | Availability can ignore cancelled reservations and scan a bounded date range. |
| Decide whether to insert | Hold the selected room row lock while checking whether an active interval starts before the new end and ends after the new start. | A second request for the same room checks the result of the first transaction after acquiring the lock. |
| Cancel a booking | Retrieve the booking by UUID and student ID, lock the matching room, and mark the row as cancelled. | The time can be booked again, and the original record remains available in the student's history. |

Two independent rooms use different row locks. The integration test deliberately sends two requests for the same room and slot because this is where a simultaneous read could otherwise lead to duplicate reservations. The winning request receives the stored booking and its UUID. The second request receives a conflict after the first write becomes visible.

## 4. Build, testing, and packaged verification

A fresh copy of the `v0.1.0` tag built on a personal Windows 11 computer with JDK 24.0.2. The clean Gradle build passed all 13 JUnit tests and Detekt. In the concurrency test, a barrier starts two requests for the same room and time together. The test expects one HTTP 201 and one HTTP 409. Hosted CI runs the build on Ubuntu with Java 17.

| Test layer | Cases | Evidence and coverage |
| --- | --- | --- |
| Domain rules | 4 | Date limits, time boundaries, adjacent slots, and normalized identifiers. |
| HTTP integration | 5 | JSON contract, booking conflicts, cancellation ownership, repetition, and concurrent requests. |
| Command-line client | 4 | Argument handling, response parsing, application errors, and an unreachable service. |

![Clean-checkout Gradle build](report-assets/01-clean-build.png)

*Figure 1. Clean checkout with all automated tests and static analysis passing.*

### 4.1 Running the published artifacts

The smoke test passed ten checks on the local packages and passed them again on the files downloaded from GitHub. It rejected an overlap, accepted the adjacent interval, and recovered a reservation after restarting the server with the same database. It also checked cancellation ownership, reopened availability, and the CLI’s response after shutdown.

To repeat the restart check, start the released JAR in a dedicated working directory, book a slot for `DEMO-1`, and save the printed UUID. Restart the server from the same directory so it opens the same H2 file. Then run `bookings --student DEMO-1` and confirm that the UUID still appears. After cancellation, the availability response should include the freed interval.

![Packaged server and CLI checks](report-assets/02-packaged-workflow.png)

*Figure 2. Local run of the packaged server and client through the reservation lifecycle.*

### 4.2 HTTP verification on the tagged build

A supplementary local run launched the server JAR built from `v0.1.0` in a fresh working directory on loopback. The client called the REST endpoints with a future date and fictional student IDs. The run used file-backed H2, matching the packaged server configuration. The Gradle integration tests use in-memory H2 and an isolated port so each test run starts from a controlled state.

| Release check | Expected result | Observed result |
| --- | --- | --- |
| Read availability for an unused future day | The first free interval starts at 08:00. | HTTP 200 and the 08:00 opening interval. |
| Create a booking with room ID `r101` | The saved room ID is normalized to `R101`. | HTTP 201 with `R101` and `ACTIVE`. |
| Compare overlap and adjacency | Reject 09:30–10:30 and allow 10:00–11:00 after booking 09:00–10:00. | HTTP 409 `BOOKING_CONFLICT` and HTTP 201, respectively. |
| Send an interval after closing time | Reject the request before saving. | HTTP 400 `INVALID_REQUEST`. |
| Request an unknown room | Return the documented room error. | HTTP 404 `ROOM_NOT_FOUND`. |
| Cancel using a different student ID | Keep the booking and return the documented booking error. | HTTP 404 `BOOKING_NOT_FOUND`. |
| Cancel twice as the owner | Both calls succeed and the same booking stays in the history. | HTTP 200 and `CANCELLED` on both calls. History retained the original UUID. |
| Reserve the released time | The cancelled interval is available to book again. | HTTP 201 with a new active booking. |
| Start two requests for the same new interval | Exactly one booking succeeds. | One HTTP 201 and one HTTP 409. |

These checks link observable responses to the booking rules. The combination of overlap rejection and adjacency acceptance checks both sides of the time boundary. Repeating the cancellation checks that retrying a successful operation after a lost client response returns the same cancelled state. The process-level CLI results in Figure 2 cover how those server responses are presented to a user.

### 4.3 JUnit results and code coverage

The Gradle HTML summary combines the server's nine tests and the client's four tests. All 13 passed, with zero failures and zero skipped tests. The package rows identify which module produced each result.

![Gradle JUnit summary of the tagged server and CLI tests](report-assets/06-gradle-junit-summary.png)

*Figure 2a. Gradle's combined HTML report for the server and command-line client.*

A temporary local Gradle configuration ran the same 13 JUnit tests with JaCoCo 0.8.13. Across the production classes in `contract`, `server`, and `cli`, it covered 169 of 205 lines (82.4%), 1,382 of 1,753 instructions, and 64 of 99 branches.

![JaCoCo coverage summary of the tagged contract, server, and CLI classes](report-assets/07-jacoco-coverage.png)

*Figure 2b. JaCoCo coverage for the same server and CLI tests on the tagged source.*

On 29 November, a second clean Windows build ran against application and build files identical to the released commit. All 13 tests passed again with zero failures and zero skips, and Detekt reported zero findings across the three modules. The JUnit and JaCoCo screenshots above capture the original tagged build. The new run is recorded in the [API verification issue](https://github.com/yangziyi0528/campus-study-room-booking/issues/2).

## 5. Performance experiment

The probe runs the availability query for one room on one date. It seeds 50,000 bookings across 400 dates in a separate H2 database. Both configurations use the same fixture and date, followed by 20 warm-up queries and 40 timed runs. H2 `EXPLAIN ANALYZE` reports the number of rows visited.

| Query configuration | Returned rows | Median time | Rows scanned |
| --- | --- | --- | --- |
| Without composite index | 125 | 0.519 ms | 50,001 |
| With composite index | 125 | 0.123 ms | 126 |

![Measured H2 query benchmark](report-assets/03-query-benchmark.png)

*Figure 3. Timings and H2 scan counts with the same fixture and query.*

The index on `(room_id, status, start_at)` lets H2 narrow the search to one room's active bookings before scanning the date range. Both queries returned the same 125 bookings. H2 scanned about 397 times fewer rows, and the median query time was about 4.2 times shorter on this fixture. The probe measured the database read. End-to-end response time and the cost of maintaining the index during writes would need separate measurements.

Run `.\gradlew.bat :server:benchmark` on Windows to repeat the probe. The [benchmark notes](https://github.com/yangziyi0528/campus-study-room-booking/blob/v0.1.0/docs/performance.md) record the fixture, measurements, and interpretation.

### 5.1 Benchmark procedure and repeat run

The benchmark inserts 125 active bookings per day for 400 days in room `R101`. It measures the same mid-fixture date in both configurations. The first run drops `booking_room_day`, then the second recreates it on `(room_id, status, start_at)`. The lookup uses equality on room and status, a start-time range from midnight up to the next midnight, and start-time ordering. A fixed record count of 125 checks that the indexed query still returns the expected number of bookings.

The timing uses the middle two observations from 40 sorted query results. H2 reports a separate scan count from the query plan. Timing captures the local cost of executing the JDBC query and reading its rows. The scan count shows how much data H2 examines for the same date and makes it easier to compare the two runs when local timing varies.

| Repeat benchmark | Matches | Median elapsed time | Rows scanned |
| --- | --- | --- | --- |
| Without the composite index | 125 | 0.357 ms | 50,001 |
| With the composite index | 125 | 0.138 ms | 126 |

The repeat run used the same local tagged code and isolated in-memory fixture. Its timings are recorded separately from Figure 3. The fixture has a single room, active rows, and a fixed execution order. A follow-up experiment would mix active and cancelled rows across multiple rooms, alternate the order of the two configurations, and measure booking writes as well as availability reads.

## 6. Continuous integration and delivery

Protected `main` requires a passing Gradle quality gate, an up-to-date PR branch, and at least one approving review. The rules also apply to administrators. The same verification job runs on pushes, pull requests, and release tags.

| Item | Workflow behavior |
| --- | --- |
| Push or pull request | Compiles the modules and runs JUnit and Detekt. |
| Tagged build | Stages the server JAR and CLI ZIP after the checks pass. |
| Publish | Checks the tag format and `main` ancestry, then publishes both packages and the release notes. |

![Hosted workflow and main branch protection](report-assets/04-hosted-ci.png)

*Figure 4. Hosted build results and the protected branch rules.*

The first hosted build encountered HTTP 429 while resolving plugin dependencies. CI was configured to try the [Google-hosted Maven Central mirror](https://docs.cloud.google.com/docs/buildpacks/java#google_cloud_hosted_maven_central_mirror) first. The next hosted builds passed with the existing dependency locks.

### 6.1 From code review to verified packages

The verification job runs a clean build on Ubuntu with Temurin 17. It compiles the Kotlin modules, runs JUnit and Detekt, and packages the application. For references beginning with `refs/tags/v`, that same job stages the server JAR and CLI ZIP and uploads them as workflow artifacts. Packaging in the verification job ties the released files to the build that passed the checks.

The release job starts only after the verification job succeeds for a tag push. It checks that the tag matches `vMAJOR.MINOR.PATCH` and that the tagged commit is reachable from `origin/main`. The workflow downloads the staged artifacts and uses `gh release create` to attach them to the existing tag with generated notes. The verification job has read access, while the publication job has write access to repository contents for creating the release.

A failed build leaves the required pull-request check unsatisfied and prevents the dependent publication job from running on a tag. If verification succeeds but the tag format or ancestry check fails, the publication job stops before creating the release. Those checks cover different points in the path from a proposed change to a published package.

## 7. Release evidence and team process

Zhang Yixin approved integration PR #1, which merged into protected `main` as `059a137`. The build passed again on `main`. Tag `v0.1.0` points to that commit and published the server JAR, CLI ZIP, and release notes. The downloaded files matched their GitHub SHA-256 digests.

[Integration PR #1](https://github.com/yangziyi0528/campus-study-room-booking/pull/1) · [PR checks](https://github.com/yangziyi0528/campus-study-room-booking/actions/runs/45931053298) · [Main build](https://github.com/yangziyi0528/campus-study-room-booking/actions/runs/45934257814) · [Release workflow](https://github.com/yangziyi0528/campus-study-room-booking/actions/runs/45934403381) · [Published files](https://github.com/yangziyi0528/campus-study-room-booking/releases/tag/v0.1.0)

![Approval, publication, and downloaded release verification](report-assets/05-release-verification.png)

*Figure 5. Review, build, release, and download verification records.*

### 7.1 Responsibilities and recorded contributions

The [team project board](https://github.com/users/yangziyi0528/projects/1) tracks the review tasks and their owners. As of 29 November 2026, all three technical tasks were marked Done. Their issue records document what was checked. The formal approval of the integration appears separately in PR #1. [PR #5](https://github.com/yangziyi0528/campus-study-room-booking/pull/5) consolidates the verification links in the project record.

| Team member | Assigned work | Recorded review evidence |
| --- | --- | --- |
| Yang Ziyi | Core REST API, booking rules, and quality gate | [Issue #2](https://github.com/yangziyi0528/campus-study-room-booking/issues/2) records the booking rules review, clean Gradle build, hosted checks, and branch protection settings. |
| Zhang Yixin | Database and performance testing | [Issue #3](https://github.com/yangziyi0528/campus-study-room-booking/issues/3#issuecomment-7255504143) records the room-lock check, concurrent requests, and repeat index measurements. [PR #1](https://github.com/yangziyi0528/campus-study-room-booking/pull/1) records the integration approval. |
| Liao Ruoqi | Command-line client and versioned release | [Issue #4](https://github.com/yangziyi0528/campus-study-room-booking/issues/4#issuecomment-7256933763) records both release files matching their published SHA-256 digests and all ten packaged checks passing. |

![GitHub project board showing the three assigned review tasks and the merged integration as Done](report-assets/08-team-review-board.png)

*Figure 6. GitHub Projects on 29 November 2026. Issues #2, #3, and #4 are marked Done.*

### 7.2 Submission materials

The submission identifies `v0.1.0` as the assessed release and includes this Markdown-exported PDF, the repository URL, and a separate attachment containing the three individual contribution statements. The instructor confirmed that verification on a personal computer was acceptable. The application and its published packages were verified on Windows.

### 7.3 Reproduce the release verification

To inspect the assessed version, check out the `v0.1.0` tag and run `.\gradlew.bat clean build` from the repository root on Windows. On a clean checkout, the outputs to look for are `server/build/libs/study-room-server.jar` and `cli/build/distributions/study-room-cli.zip`. The build log records the automated checks and the package build.

To verify the published copies, download the JAR and ZIP from the tagged GitHub release. Use `Get-FileHash -Algorithm SHA256` on each downloaded file and compare it with its published digest. Start the downloaded JAR in an empty working directory, then extract and run the matching client ZIP. Successful digest checks establish that the downloaded files match the release, and the booking workflow checks that the two files run together.

## 8. References and assistance

- Software Development Tools Continuous Assessment Brief, 2026–2027, Assignment 2.
- [Spring Boot Kotlin support](https://docs.spring.io/spring-boot/3.5/reference/features/kotlin.html), [H2](https://github.com/h2database/h2database), [Picocli](https://picocli.info/), and [Kotlin Gradle configuration](https://kotlinlang.org/docs/gradle-configure-project.html).
- [Detekt](https://detekt.dev/docs/1.23.8/gettingstarted/gradle/) and [GitHub CLI release documentation](https://cli.github.com/manual/gh_release_create).

Codex helped draft the initial application code, automated tests, and the GitHub Actions workflow configuration. It also provided coding guidance and helped with debugging, text editing, layout, and file organization.
