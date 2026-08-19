<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Event-Driven Architecture — <code>chat-system-eda</code></h1>
<p>A <strong>CQRS-style, event-driven</strong> implementation of the chat system. Commands flow one way through an internal command bus; domain events flow the other way through Kafka, decoupling producers from consumers entirely.</p>
<h2>Purpose</h2>
<p>Demonstrates asynchronous, loosely-coupled processing at scale — new behavior can be added by subscribing to a Kafka topic, with zero changes to the write path.</p>
<h2>Tech stack</h2>
<ul>
<li>Spring Boot 3.2.5, Java 21</li>
<li>Apache Kafka (+ Zookeeper, Kafka UI) via Docker Compose</li>
<li>Raw WebSocket with a JSON command envelope</li>
<li>Postgres/JPA on the classpath, Spring Security configured</li>
<li>Micrometer + Prometheus, tagged <code>app=chat-system-eda</code></li>
</ul>
<h2>Components</h2>
<h3>API layer (<code>api/</code>)</h3>

Component | Responsibility
-- | --
AuthController | REST login, dispatches AuthenticateUserCommand
ChatWebSocketHandler | Single WebSocket endpoint (/ws-chat/{roomId}) multiplexing join/send/leave via a JSON type field
WebSocketConfig | Wires the handler with the command bus, ObjectMapper, delivery handler, and metrics


<h3>Domain (<code>domain/</code>)</h3>
<p>Deliberately minimal — <code>ChatRoom</code> (id + members), <code>Message</code> (self-assigns UUID + timestamp at construction), <code>User</code> (username + token).</p>
<h3>Supporting infrastructure</h3>
<ul>
<li><code>RoomRepository</code>, <code>UserRepository</code> — <code>ConcurrentHashMap</code> stores</li>
<li><code>EdaMetrics</code> — session gauge, throughput/delivery counters, delivery-latency <code>DistributionSummary</code> (p95)</li>
<li><code>SecurityConfig</code> — Spring Security scaffolded (CSRF disabled, endpoints explicitly permitted)</li>
<li><code>JacksonConfig</code> — registers <code>JavaTimeModule</code> for correct <code>Instant</code> serialization over Kafka</li>
</ul>
<h2>Message send — sequence</h2>
<ol>
<li>Client sends <code>{"type": "send", "userId", "roomId", "content"}</code> over WebSocket</li>
<li><code>ChatWebSocketHandler</code> parses it into a <code>SendMessageCommand</code>, dispatches on the <code>CommandBus</code></li>
<li><code>SendMessageHandler</code> runs asynchronously, builds a <code>Message</code>, publishes <code>MessageSentEvent</code> to Kafka</li>
<li><code>EventSubscriber</code>'s listener (8-way concurrent) hands off to <code>MessageDeliveryHandler</code></li>
<li><code>MessageDeliveryHandler</code> fans out to every session in the room via its broadcast pool, records metrics, publishes <code>MessageDeliveredEvent</code></li>
<li><code>HistoryPersistenceHandler</code> persists the delivery record</li>
</ol>
<h2>Design highlights</h2>
<ul>
<li><strong>True decoupling via Kafka</strong> — producers and consumers know nothing about each other.</li>
<li><strong>Dedicated thread pools per concern</strong> — Kafka listener threads, command dispatch, and WebSocket broadcast are isolated, so no single slow component creates backpressure elsewhere.</li>
<li><strong>Per-topic consumer concurrency</strong> tuned to expected load — real capacity-planning, not defaults left untouched.</li>
<li><strong>Production-shaped scaffolding already in place</strong> — Postgres/JPA, Spring Security, and Prometheus-ready metrics mean the path from demo to production is short.</li>
<li><strong>Self-contained domain objects</strong> — <code>Message</code> guarantees its own identity and timestamp at construction time.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>