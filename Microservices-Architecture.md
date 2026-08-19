<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Microservices Architecture — <code>chat-system-microservices</code></h1>
<p>A <strong>distributed microservices</strong> implementation of the chat system — four independently deployable Spring Boot services fronted by a Spring Cloud Gateway, decomposed by bounded context.</p>
<h2>Purpose</h2>
<p>Demonstrates service autonomy: independent deployment, scaling, and datastores per service, with Kafka used precisely where asynchronous fan-out adds value.</p>
<h2>Tech stack</h2>
<ul>
<li>Spring Boot 3.2.5, Java 21, Maven multi-module (parent POM + 4 child modules)</li>
<li>Spring Cloud Gateway (reactive) as the single entry point</li>
<li>Apache Kafka for cross-service message fan-out</li>
<li>Spring Data JPA + H2 (per-service datasource) for durable persistence</li>
<li>STOMP over WebSocket for real-time delivery</li>
<li>Micrometer + Prometheus per service</li>
</ul>
<h2>Services</h2>
<h3>API Gateway (<code>api-gateway/</code>, :8080)</h3>
<ul>
<li>Reactive Spring Cloud Gateway; routes REST traffic by path predicate:
<ul>
<li><code>/auth/**</code> → identity-service (8081)</li>
<li><code>/chat/history/**</code>, <code>/chat/*</code> → chat-service (8082)</li>
<li><code>/rooms/**</code>, <code>/presence/**</code> → messaging-service (8083)</li>
</ul>
</li>
<li>Global CORS config with a <code>DedupeResponseHeader</code> filter</li>
<li>WebSocket/STOMP traffic bypasses the gateway and connects directly to the owning service</li>
</ul>
<h3>Identity Service (<code>identity-service/</code>, :8081)</h3>
<p>Owns users and presence.</p>

Component | Responsibility
-- | --
AuthController | POST /auth/login — credential check against JPA-backed User
PresenceController | PUT /presence/{userId}, GET /presence
User, Presence | JPA entities
UserRepository, PresenceRepository | Spring Data JPA repositories


<h2>Message send — sequence</h2>
<ol>
<li>Client connects via STOMP directly to chat-service (<code>/ws-chat</code>) and sends to <code>/app/send</code></li>
<li><code>ChatWebSocketController</code> persists the message, forwards it to messaging-service's <code>/app/deliver</code></li>
<li><code>DeliverController</code> confirms persistence via a REST call back to chat-service (latency measured), then publishes to Kafka topic <code>chat-messages</code> (latency measured)</li>
<li><code>KafkaMessageForwarder</code> consumes from Kafka and rebroadcasts to all STOMP subscribers on <code>/topic/messages</code></li>
<li>Every hop is individually timed via Micrometer</li>
</ol>
<h2>Design highlights</h2>
<ul>
<li><strong>True service autonomy</strong> — separate <code>pom.xml</code>, port, and datasource per service; independently buildable and deployable.</li>
<li><strong>Gateway centralizes REST routing while staying out of the way of stateful WebSocket connections.</strong></li>
<li><strong>Kafka scoped precisely to where it's needed</strong> — only messaging-service touches it.</li>
<li><strong>Deliberate thread-pool sizing</strong> (200–500 threads, 20K queue) for the highest-throughput service in the system.</li>
<li><strong>Per-hop observability</strong> — REST, Kafka-publish, and delivery latency are separate timers, making cross-service bottlenecks individually diagnosable.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>