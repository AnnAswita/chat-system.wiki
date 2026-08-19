<html>
<body>
<!--StartFragment--><h1 dir="ltr">Chat System — Architecture Prototypes</h1>

<p dir="ltr">This repository contains <strong>three independent implementations of the same chat system domain</strong> — rooms, messages, presence, and authentication — each built using a different architectural style. The goal of the project is to explore how the same functional requirements are shaped by different architectural decisions around coupling, scalability, and deployment.</p>

<h2 dir="ltr">Prototypes</h2>

<div dir="ltr">
Prototype | Style | Page
-- | -- | --
chat-system-layered | Classic layered (N-tier) architecture | [[Layered-Architecture]]
chat-system-eda | Event-driven architecture (CQRS + Kafka) | [[Event-Driven-Architecture]]
chat-system-microservices | Distributed microservices + API Gateway | [[Microservices-Architecture]]

</div>

<h2 dir="ltr">Cross-cutting documentation</h2>

<ul dir="ltr">
<li>[[Common-Design-and-Architecture]] — shared domain model, technology baseline, and architectural principles across all three prototypes, plus a side-by-side comparison.</li>
</ul>

<h2 dir="ltr">Quick orientation</h2>

<p dir="ltr">All three prototypes are built on <strong>Spring Boot 3.2.5 / Java 21</strong>, implement the same core chat concepts (rooms, messages, users, presence), and use <strong>STOMP-over-WebSocket</strong> for real-time delivery and <strong>Micrometer/Prometheus</strong> for observability. What differs is <em>how components are organized, how they communicate, and how the system is deployed</em> — making this a practical case study in trading off simplicity, decoupling, and operational complexity.</p><!--EndFragment-->
</body>
</html>