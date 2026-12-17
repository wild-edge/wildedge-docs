<div class="we-map-fit">
<div class="we-map" role="figure" aria-label="WildEdge data flow: the WildEdge SDK, an OpenTelemetry SDK in your app, or an LLM gateway sends events to your project. You use events as runs and traces, SQL charts and dashboards, and datasets. Score saved dataset outputs with code checks, an LLM judge, or human review, or export datasets for training. Your AI agent works across all of it over MCP.">
<div class="we-step"><span>01</span> Collect</div>
<div class="we-row we-row-3">
<a class="we-node" href="/setup/sdk"><strong>WildEdge SDK</strong><span>Python, Swift, Kotlin, with no dependencies. On-device and cloud model calls, with device context.</span></a>
<a class="we-node" href="/setup/opentelemetry"><strong>OpenTelemetry SDK</strong><span>The GenAI instrumentation you already use, for OpenAI, Anthropic, Ollama and more.</span><span class="we-chips"><code>OTLP</code></span></a>
<a class="we-node" href="/llm-gateways"><strong>LLM gateway</strong><span>LiteLLM, OpenRouter, Bifrost. Cloud calls, no app changes.</span><span class="we-chips"><code>OTLP</code></span></a>
</div>
<div></div>
<div class="we-merge we-merge-3" aria-hidden="true"><i></i><i></i><i></i></div>
<div class="we-step"><span>02</span> Store</div>
<a class="we-node we-node-core" href="/monitoring/events.html"><strong>Events in your project</strong><span class="we-chips"><code>inference</code><code>model_load</code><code>error</code><code>feedback</code><code>span</code></span></a>
<div></div>
<div class="we-fan" aria-hidden="true"><i></i><i></i><i></i></div>
<div class="we-step"><span>03</span> Use</div>
<div class="we-row we-row-3">
<div class="we-lane">
<a class="we-node" href="/monitoring/runs.html"><strong>Runs and traces</strong><span>Follow model calls, agent steps and tools within a run.</span></a>
</div>
<div class="we-lane">
<a class="we-node" href="/monitoring/query.html"><strong>SQL and charts</strong><span>Sandboxed read-only SQL on the <code>events</code> table. Save results as charts.</span></a>
<div class="we-down" aria-hidden="true"></div>
<a class="we-node" href="/monitoring/dashboards.html"><strong>Dashboards</strong><span>Related charts in one time window.</span></a>
</div>
<div class="we-lane">
<a class="we-node" href="/datasets-and-training/datasets.html"><strong>Datasets</strong><span>Curate captured inputs and outputs.</span></a>
<div class="we-outcomes">
<a class="we-node" href="/datasets-and-training/datasets.html#score-a-dataset"><strong>Dataset scoring</strong><span>Code checks, LLM judge, human review</span></a>
<a class="we-node we-node-out" href="/datasets-and-training/training.html"><strong class="we-node-title"><span>Training export</span><Badge type="tip" text="Beta" /></strong><span>Export reviewed examples for training.</span></a>
</div>
</div>
</div>
<div></div>
<a class="we-agent" href="/connect-agent"><span class="we-agent-tag">MCP</span><span><strong>Your AI agent</strong> works across your project: reads events, follows runs, writes SQL, builds dashboards.</span></a>
</div>
</div>
