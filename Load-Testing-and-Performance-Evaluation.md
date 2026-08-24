<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Load Testing and Performance Evaluation</h1>
<h2>1. Overview</h2>
<p>This directory contains the <strong>k6 load-testing scripts</strong> used for the experimental evaluation of the real-time chat application developed for the research project <em>"Comparative Evaluation of Distributed Architectural Patterns for Real-Time Systems."</em></p>
<p>The study compares three implementations of the same real-time chat domain:</p>
<ul>
<li><strong>Layered Architecture</strong></li>
<li><strong>Event-Driven Architecture (EDA)</strong></li>
<li><strong>Microservices Architecture</strong></li>
</ul>
<p>The purpose of the load tests was to apply controlled and progressively increasing workloads to each implementation and observe their performance behaviour.</p>
<p>The experiments focused on metrics including <strong>message-delivery latency, throughput, CPU utilisation, JVM heap utilisation, HTTP request rate, and error behaviour</strong>.</p>
<h2>2. Workload Configuration</h2>
<p>Three workload levels were used: <strong>Low, Medium, and High</strong>.</p>

Workload | Concurrent Users (VUs) | Rooms | Message Rate per User | Approx. Theoretical Offered Rate
-- | -- | -- | -- | --
Low | 150 | 15 | ~15 msg/s/user | ~2,250 msg/s
Medium | 200 | 20 | 20 msg/s/user | ~4,000 msg/s
High | 250 | 25 | 25 msg/s/user | ~6,250 msg/s


<p>The applications, k6, Prometheus, and Grafana were executed on the same host machine, while Kafka was operated through Docker Desktop.</p>
<p>Consequently, the benchmark results should be interpreted as a <strong>controlled comparative evaluation of the implemented prototypes</strong>, rather than as production-scale performance limits for the architectural patterns themselves.</p>
<h2>11. Known Measurement Limitation</h2>
<p>During the Event-Driven Architecture experiments, the configured delivery-latency instrumentation produced anomalous values that were not considered sufficiently reliable for comparative analysis.</p>
<p>These measurements were therefore <strong>not replaced, estimated, or fabricated</strong>. The affected EDA latency results were excluded from the comparative latency conclusions.</p>
<p>The remaining valid measurements were retained for the architectural evaluation.</p>
<h2>12. Reproducibility</h2>
<p>The load-test scripts are included in this repository to document the workload used during the experiments and improve the reproducibility of the research.</p>
<p>When reproducing the experiments, results may differ depending on factors such as:</p>
<ul>
<li>hardware configuration;</li>
<li>operating system;</li>
<li>JVM behaviour;</li>
<li>Kafka configuration;</li>
<li>available CPU and memory;</li>
<li>background processes;</li>
<li>network configuration; and</li>
<li>versions of the supporting technologies.</li>
</ul>
<p>The results reported in the thesis therefore represent the behaviour of the three implemented architectures under the specified experimental environment and workloads.</p></body></html><!--EndFragment-->
</body>
</html>