<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Common Design &amp; Architecture — Across All Three Prototypes</h1>
<p>All three prototypes (<code>chat-system-layered</code>, <code>chat-system-eda</code>, <code>chat-system-microservices</code>) solve the <strong>same problem</strong> — real-time chat with rooms, messages, users, and presence — and share a common technology baseline and set of design principles. This page captures what's shared, so each architecture-specific page can focus purely on what's different.</p>
<h2>Shared domain concepts</h2>
<p>Every prototype models the same core entities, even though the concrete class shapes differ slightly per module:</p>

Concept | Represents
-- | --
User | An identity that can authenticate and hold online/offline presence
ChatRoom | A named space with a set of participants/members
Message | Content sent by a user into a room, with an identity and timestamp
Presence | A user's online/offline status, broadcast to interested parties
Session | A live WebSocket connection tied to a user


<h2>Why build the same system three ways</h2>
<p>This project's value is in the <strong>comparison</strong>, not any single implementation:</p>
<ul>
<li>The <strong>layered</strong> version shows how far a well-organized monolith gets you with clear boundaries and no distributed-systems overhead.</li>
<li>The <strong>event-driven</strong> version shows how introducing an event backbone (Kafka) changes coupling and enables independent scaling of processing logic without touching the write path.</li>
<li>The <strong>microservices</strong> version shows what happens when those same boundaries are pushed all the way to separate deployable services — trading operational simplicity for independent scalability, deployment, and failure isolation.</li>
</ul>
<p>The three prototypes form a practical illustration of the trade-offs between <strong>simplicity</strong>, <strong>decoupling</strong>, and <strong>operational complexity</strong> — the same core requirements, three different points on that spectrum.</p></body></html><!--EndFragment-->
</body>
</html>