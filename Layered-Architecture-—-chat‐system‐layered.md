<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Layered Architecture — <code>chat-system-layered</code></h1>
<p>A classic <strong>N-tier / layered</strong> Spring Boot implementation of the chat system, organized around a strict one-way dependency flow: <code>presentation → application → domain ← infrastructure</code>.</p>
<h2>Purpose</h2>
<p>Demonstrates a conventional, synchronous request/response architecture with clean separation of concerns and textbook dependency-inversion between the domain and infrastructure layers.</p>
<h2>Tech stack</h2>
<ul>
<li>Spring Boot 3.2.5, Java 21</li>
<li>STOMP over WebSocket (SockJS) + a supplementary raw WebSocket endpoint</li>
<li>In-memory persistence (<code>ConcurrentHashMap</code>)</li>
<li>Micrometer + Prometheus for metrics</li>
</ul>
<h2>Layers</h2>
<h3>1. Presentation (<code>presentation/</code>)</h3>
<p>REST controllers, STOMP controller, WebSocket/CORS configuration, and DTOs.</p>

Component | Responsibility
-- | --
AuthController | Login endpoint
ChatController | Send / history REST endpoints
RoomController | Room creation
WebSocketController | STOMP @MessageMapping("/chat.send") handler
WebSocketConfig | Registers STOMP broker (/topic), app prefix (/app), SockJS endpoint (/ws-chat)
ChatMessageDTO, LoginRequest | Wire-format transfer objects, decoupled from the domain model


<h2>Message send — sequence</h2>
<ol>
<li>Client sends via REST (<code>POST /api/chat/send/{roomId}</code>) or STOMP (<code>/app/chat.send</code>)</li>
<li>Controller builds a <code>SendMessageCommand</code> → <code>ChatService.sendMessage()</code></li>
<li><code>ChatService</code> loads the <code>ChatRoom</code>, builds a validated <code>Message</code>, appends and saves it, logs the event, records latency</li>
<li><code>MessagingService.sendToRoom()</code> converts to <code>ChatMessageDTO</code> and broadcasts to <code>/topic/rooms/{roomId}</code></li>
<li>Micrometer records latency and throughput, exposed via Actuator/Prometheus</li>
</ol>
<h2>Design highlights</h2>
<ul>
<li><strong>Clean dependency direction</strong> — domain has zero Spring imports; only application and infrastructure depend on the framework.</li>
<li><strong>Concurrency-aware collections</strong> throughout (<code>ConcurrentHashMap</code>, <code>CopyOnWriteArrayList</code>) for safe concurrent access.</li>
<li><strong>Observability built in from the start</strong> — nearly every service method is individually timed with percentile histograms.</li>
<li><strong>Two transport options</strong> — STOMP for full room-scoped pub/sub, and a raw WebSocket endpoint for simpler broadcast-style clients.</li>
<li><strong>Swap-ready persistence</strong> — <code>ChatRepository</code>'s interface means a durable store (H2 is already a declared dependency) can be dropped in without touching domain or application code.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>