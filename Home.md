<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Chat System — Architecture Prototypes</h1>
<p>This repository contains <strong>three independent implementations of the same chat system domain</strong> — rooms, messages, presence, and authentication — each built using a different architectural style. The goal of the project is to explore how the same functional requirements are shaped by different architectural decisions around coupling, scalability, and deployment.</p>
<h2>Prototypes</h2>

Prototype | Style | Page
-- | -- | --
chat-system-layered | Classic layered (N-tier) architecture | [[Layered-Architecture]]
chat-system-eda | Event-driven architecture (CQRS + Kafka) | [[Event-Driven-Architecture]]
chat-system-microservices | Distributed microservices + API Gateway | [[Microservices-Architecture]]


<h2>Cross-cutting documentation</h2>
<ul>
<li>[[Common-Design-and-Architecture]] — shared domain model, technology baseline, and architectural principles across all three prototypes, plus a side-by-side comparison.</li>
<li>[[Load-Testing-and-Performance-Evaluation]] — k6 load-testing setup, workload configuration, and monitoring stack used to benchmark all three prototypes.</li>
</ul>
<h2>Quick orientation</h2>
<p>All three prototypes are built on <strong>Spring Boot 3.2.5 / Java 21</strong>, implement the same core chat concepts (rooms, messages, users, presence), and use <strong>STOMP-over-WebSocket</strong> for real-time delivery and <strong>Micrometer/Prometheus</strong> for observability. What differs is <em>how components are organized, how they communicate, and how the system is deployed</em> — making this a practical case study in trading off simplicity, decoupling, and operational complexity.</p></body></html><!--EndFragment-->
</body>
</html>