Post ID: POST-20261221-000395

📜 When Bank of America moved its core banking workloads from WebSphere on Java 8 to Tomcat on OpenShift, load testing exposed 500 ms garbage collection pauses and jittery p99 latencies that threatened transaction consistency in high-value insurance and administration systems.

The migration team traced the instability to three subtle concurrency leaks: CompletableFuture fan-out without a dedicated executor starving shared resources, MDC context bleeding across pooled threads like digital residue, and a non-thread-safe HashSet racing for shared state under peak load. 🔧

In Rust-based backends for banking, similar issues surface when async runtime configurations ignore isolation, but Java 8’s default executors often hide these faults until saturation hits hard. 🦉

Switching to Tomcat demanded explicit resource discipline that Java’s older ecosystem sometimes glossed over.

The fixes were surgical: binding CompletableFuture tasks to a custom executor pool, scrubbing MDC contexts before thread return, and replacing the mutable HashSet with an atomic-backed concurrent map. These adjustments flattened GC spikes and restored steady response times during sustained traffic surges. 🦀

Building performant financial infrastructure demands this same rigor in every layer, where elegance without explicit isolation becomes a liability.

https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes

Link: 1
0 = no link. /change_url DRAFT-20261221-000395 <0|1|2|3|4|5|url>
1. https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes
2. https://events.infoq.com
3. https://certification.qconferences.com/leadership
4. https://spreadprivacy.com
5. https://x.com/kdhana2004/status/2134938271344132182

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:7880 out:270