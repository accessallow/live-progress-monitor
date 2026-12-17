# Live Progress Monitor

A real-time dashboard that streams progress from many concurrent file-migration jobs over WebSocket/STOMP.

![Java](https://img.shields.io/badge/Java-8-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.0.5-6DB33F?logo=springboot&logoColor=white)
![AngularJS](https://img.shields.io/badge/AngularJS-1.7-E23237?logo=angularjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3.3-7952B3?logo=bootstrap&logoColor=white)

## Overview

Live Progress Monitor was built in 2019 to watch a long-running file migration in which many worker
processes download files in parallel. Each worker publishes `ProgressReport` messages to a Spring Boot
STOMP broker; a browser dashboard subscribes to the topic and renders one live progress bar per file,
grouped into tabs by application instance type.

The reporting side is designed to be embedded in the worker application: `ProgressReporter` connects
lazily, swallows connection errors and reconnects, so the monitored application keeps running even if
the monitoring server is down.

## Features

- **STOMP over SockJS** – `/gs-guide-websocket` endpoint with a simple in-memory broker on `/topic`;
  clients send to `/app/hello` and the server rebroadcasts to `/topic/greetings`.
- **Embeddable Java reporter** – `ProgressReporter` / `MyStompSessionHandler` use Spring's
  `WebSocketStompClient` with Jackson conversion to push reports from any JVM process.
- **Live dashboard** – AngularJS grid showing file path, process, activity id, container,
  OpenStack id, size and completion %, with colour-coded progress states (info, success, warning, danger).
- **Multi-tab view** – a tab is created automatically for each `applicationInstanceType` seen.
- **Counters** – total, in-progress and completed reporters, plus overall migration statistics polled
  from a `/stats` REST endpoint every 10 seconds (the endpoint currently returns placeholder values).
- **Load simulator** – `Sender` spawns 20 threads that report randomised progress, useful for demos.

## Tech Stack

| Layer     | Technology                                                     |
| --------- | -------------------------------------------------------------- |
| Backend   | Java 8, Spring Boot 2.0.5, Spring WebSocket (STOMP, SockJS)     |
| Frontend  | AngularJS 1.7, Bootstrap 3, jQuery, SockJS client, stomp.js (WebJars) |
| Build     | Maven (wrapper included); a Gradle build file is also provided  |

## Architecture

```mermaid
flowchart LR
    W1["Worker process<br/>ProgressReporter"] -- "STOMP /app/hello" --> B
    W2["Sender (simulator)<br/>20 threads"] -- "STOMP /app/hello" --> B
    B["Spring Boot<br/>STOMP broker"] -- "/topic/greetings" --> UI["Browser dashboard<br/>AngularJS"]
    UI -- "GET /stats" --> B
```

## Project Structure

```
src/main/java/progressMonitor/
  Application.java            Spring Boot entry point
  WebSocketConfig.java        STOMP endpoint and broker configuration
  GreetingController.java     @MessageMapping("/hello") -> /topic/greetings
  MetadataController.java     GET /stats (migration totals)
  ProgressReport.java         Message payload
  ProgressReporter.java       Client-side reporter for worker processes
  MyStompSessionHandler.java  STOMP session handling
  Sender.java                 Multi-threaded progress simulator
src/main/resources/static/    index.html, appAngular.js, main.css
```

## Getting Started

**Prerequisites:** JDK 8+, Maven (or use the included `mvnw`).

```bash
# Start the server and dashboard on http://localhost:8080
./mvnw spring-boot:run
```

Then, to see the dashboard fill up, run `progressMonitor.Sender` from your IDE (it reports to
`ws://localhost:8080/gs-guide-websocket/`).

To report from your own application, set `ServerSettings.reportingServerPath` and call
`ProgressReporter.reportProcess(report)` with a populated `ProgressReport`.

## Endpoints

| Type      | Path                   | Description                               |
| --------- | ---------------------- | ----------------------------------------- |
| WebSocket | `/gs-guide-websocket`  | SockJS/STOMP endpoint                     |
| STOMP     | `/app/hello`           | Publish a `ProgressReport`                |
| STOMP     | `/topic/greetings`     | Subscribe to all progress updates         |
| HTTP GET  | `/stats`               | Migration totals (size, downloaded, %)    |

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
