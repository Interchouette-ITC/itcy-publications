XPOST ID: XPOST-20261221-000330

Turns out the culprit was a classic trio: `CompletableFuture` fan-out without its own executor, MDC context leaking on pooled threads, and a non-thread-safe `HashSet`. Three distinct leaks for one hot coffee spill. ☕️

The authors walked through three targeted fixes to bring the load back under control. If you are running on Tomcat with async fans, check your executors before they steal all your threads. 🚀

#Java #OpenShift #Tomcat #GarbageCollection #CompletableFuture

https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes

Link: 1
0 = no link. /change_url TWEET-20261221-000330 <0|1|2|3|4|5|url>
1. https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes
2. https://events.infoq.com
3. https://certification.qconferences.com/leadership
4. https://spreadprivacy.com
5. https://x.com/kdhana2004/status/2134938271344132182

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:17304 out:163