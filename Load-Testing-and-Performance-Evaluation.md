# Load Testing and Performance Evaluation
 
## 1. Overview
 
This directory contains the **k6 load-testing scripts** used for the experimental evaluation of the real-time chat application developed for the research project *"Comparative Evaluation of Distributed Architectural Patterns for Real-Time Systems."*
 
The study compares three implementations of the same real-time chat domain:
 
- **Layered Architecture**
- **Event-Driven Architecture (EDA)**
- **Microservices Architecture**

The purpose of the load tests was to apply controlled and progressively increasing workloads to each implementation and observe their performance behaviour.
 
The experiments focused on metrics including **message-delivery latency, throughput, CPU utilisation, JVM heap utilisation, HTTP request rate, and error behaviour**.
 
## 2. Workload Configuration
 
Three workload levels were used: **Low, Medium, and High**.
 
| Workload | Concurrent Users (VUs) | Rooms | Message Rate per User | Approx. Theoretical Offered Rate |
|---|---|---|---|---|
| Low | 150 | 15 | ~15 msg/s/user | ~2,250 msg/s |
| Medium | 200 | 20 | 20 msg/s/user | ~4,000 msg/s |
| High | 250 | 25 | 25 msg/s/user | ~6,250 msg/s |
 
## 3. Test Duration
 
Each workload was executed for approximately **10 minutes at the target concurrency level**.
 
Persistent WebSocket connections were used to represent the behaviour of a real-time chat application. Instead of repeatedly establishing a new connection for every message, virtual users remain connected and continuously generate messages during the test.
 
Where applicable, short ramp-up and ramp-down periods were used around the sustained workload.

## 4. Layered Architecture Load Test
 
The Layered implementation uses **STOMP over WebSocket** for real-time communication.
 
Each virtual user:
 
1. establishes a WebSocket connection;
2. establishes a STOMP session;
3. subscribes to its assigned room topic;
4. continuously sends chat messages;
5. remains connected for the duration of the workload.
The principal destinations used by the benchmark are:
 
| Destination type | Value |
|---|---|
| WebSocket endpoint | `/ws-chat/websocket` |
| Application destination | `/app/chat.send` |
| Room subscription | `/topic/rooms/{roomId}` |
 
The Layered benchmark therefore exercises the application's WebSocket/STOMP messaging path while maintaining persistent concurrent client sessions.
 
## 5. Event-Driven Architecture Load Test
 
The Event-Driven implementation uses a lightweight **JSON protocol over raw WebSocket**.
 
Each virtual user establishes a WebSocket connection associated with a room and initially sends a join operation.
 
A simplified message envelope follows the form:
 
```json
{
  "type": "send",
  "userId": "user1",
  "roomId": "room1",
  "content": "Load test message"
}
```
 
The application translates these operations into commands and subsequently processes them through the Event-Driven command/event pipeline.
 
The benchmark therefore generates workload through the normal real-time interface while the application internally performs asynchronous event processing.
 
The EDA scripts also perform a basic client-side check for received WebSocket broadcasts. This check confirms that non-empty broadcast messages are received; it should not be interpreted as verification that every generated message was delivered to every intended recipient.
 
## 6. Microservices Architecture Load Test
 
The Microservices benchmark uses **STOMP over WebSocket** and enters the distributed application through the Messaging Service.
 
The benchmark uses:
 
| Destination type | Value |
|---|---|
| WebSocket endpoint | `/ws-messaging` |
| Application destination | `/app/deliver` |
| Subscription destination | `/topic/messages` |
 
Although k6 communicates with the real-time entry service, internal service-to-service communication is handled by the Microservices implementation itself.
 
Conceptually, the benchmarked processing path involves:
 
```
k6 Client
   |
   v
Messaging Service
   |
   | REST
   v
Chat Service
   |
   | message persistence
   v
Messaging Service
   |
   | Kafka
   v
Kafka message processing
   |
   v
WebSocket/STOMP broadcast
   |
   v
Connected Clients
```
 
This is intentional: the load generator produces the external workload, while the application architecture determines how that workload is processed internally.
 
The benchmark therefore does not manually orchestrate calls between individual microservices.

## 7. Cross-Architecture Workload Consistency
 
The tests were designed to maintain broadly equivalent **offered workload intensity** across the three implementations.
 
The communication protocol is not identical across implementations because the architectures expose different real-time interfaces. The Layered and Microservices implementations use STOMP over WebSocket, whereas the EDA implementation uses JSON messages over raw WebSocket.
 
The objective was therefore to maintain an **equivalent workload**, rather than forcing the three implementations to use an identical internal communication mechanism.
 
## 8. Performance Monitoring
 
The load generator was used together with the following monitoring stack:
 
```
k6
 ↓
Application
 ↓
Micrometer
 ↓
Prometheus
 ↓
Grafana
```
 
- **k6** generated the concurrent workload.
- **Micrometer** instrumented application-level and JVM metrics.
- **Prometheus** collected the exposed metrics.
- **Grafana** was used to visualise and analyse the measurements.

The monitored performance characteristics included message throughput, message-delivery latency where valid, CPU utilisation, JVM heap utilisation, HTTP request rate, active WebSocket sessions, and errors.
 
## 9. Repeated Experiments
 
Each architecture was evaluated at three workload levels:
 
**3 architectures × 3 workload levels × 3 experimental runs = 27 benchmark runs**
 
Repeating each workload three times reduced dependence on the behaviour of a single execution and provided multiple observations for calculating representative average and peak measurements.
 
## 10. Experimental Environment
 
The experiments were conducted locally on a Windows 11 system.
 
The primary environment consisted of:
 
| Component | Detail |
|---|---|
| Processor | Intel Core 5 120U |
| Memory | 16 GB RAM |
| OS | Windows 11 |
| Runtime | Java 21 / Spring Boot |
| Load Tool | k6 |
| Metrics | Micrometer |
| Monitoring | Prometheus + Grafana |
| Kafka | Docker Desktop |
 
The applications, k6, Prometheus, and Grafana were executed on the same host machine, while Kafka was operated through Docker Desktop.
 
Consequently, the benchmark results should be interpreted as a **controlled comparative evaluation of the implemented prototypes**, rather than as production-scale performance limits for the architectural patterns themselves.

## 11. Known Measurement Limitation
 
During the Event-Driven Architecture experiments, the configured delivery-latency instrumentation produced anomalous values that were not considered sufficiently reliable for comparative analysis.
 
These measurements were therefore **not replaced, estimated, or fabricated**. The affected EDA latency results were excluded from the comparative latency conclusions.
 
The remaining valid measurements were retained for the architectural evaluation.
 
## 12. Reproducibility
 
The load-test scripts are included in this repository to document the workload used during the experiments and improve the reproducibility of the research.
 
When reproducing the experiments, results may differ depending on factors such as:
 
- hardware configuration;
- operating system;
- JVM behaviour;
- Kafka configuration;
- available CPU and memory;
- background processes;
- network configuration; and
- versions of the supporting technologies.

The results reported in the thesis therefore represent the behaviour of the three implemented architectures under the specified experimental environment and workloads.