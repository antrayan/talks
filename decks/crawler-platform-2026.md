---
title: "Crawler Platform: 2026 Highlights"
info: Four stories from a year on a crawler platform — decoupling, isolation, resilience, observability
theme: ./themes/noir
colorSchema: dark
layout: cover
transition: fade
---

###### Self review · 2026

# Crawler Platform:<br><span class="accent">2026 Highlights</span>

Four stories: the problem, the solution, the result

<div class="mt-12 flex gap-3">
  <span class="tag hot">01 Decoupling</span>
  <span class="tag hot">02 Isolation</span>
  <span class="tag hot">03 Resilience</span>
  <span class="tag hot">04 Observability</span>
</div>

<!--
Four pieces of work with the biggest impact this year. Each one is a single slide: problem, solution, result.
-->

---

###### Context

# The platform in 30 seconds

<div class="flow mt-8">
  <div class="card"><div class="card-title">Scheduler</div><div class="card-sub">decides <b>when</b> a crawler runs</div></div>
  <div class="arrow">→</div>
  <div class="card hot"><div class="card-title">Executor</div><div class="card-sub"><b>runs</b> crawler plugins</div></div>
  <div class="arrow">→</div>
  <div class="card"><div class="card-title">Output Processor</div><div class="card-sub"><b>delivers</b> the results</div></div>
  <div class="arrow">→</div>
  <div class="card"><div class="card-title">Consumers</div><div class="card-sub">pipelines, storage, email</div></div>
</div>

<div class="mt-4 text-sm muted text-center">services talk to each other through Kafka · each one is deployed separately</div>

<!--
Crawler plugins are loaded into the Executor at runtime.

Because services are deployed separately, any change in the messages between them has to be rolled out step by step.
-->

---

###### 01 · Decoupling

# Our services stop breaking because of others

<div class="grid grid-cols-2 gap-6 mt-2">

<div class="card">
  <div class="tag mb-3">Problem</div>
  <div class="text-sm leading-7">Our services depended on the <b>internal formats of two other teams' systems</b>. Any change on their side could break us.</div>
  <div class="text-sm muted mt-2">Like a postman who must know every sender's paperwork.</div>
</div>

<div v-click class="card hot">
  <div class="tag hot mb-3">Solution</div>
  <div class="text-sm leading-7">Every parcel now has a <b>clear label</b>. We read only the label and pass the content on as-is, without opening it.</div>
</div>

</div>

<div v-click class="mt-3">
  <div class="tag alt mb-2" style="border-color:var(--noir-alt)">Result</div>
  <div class="grid grid-cols-3 gap-4">
    <div class="card cool flex items-center gap-3 py-2"><span class="text-2xl font-bold alt">0</span><span class="font-medium leading-5">code changes for a new crawler setting</span></div>
    <div class="card cool flex items-center gap-3 py-2"><span class="text-2xl font-bold alt">2</span><span class="font-medium leading-5">dependencies on other teams removed</span></div>
    <div class="card cool flex items-center gap-3 py-2"><span class="text-2xl font-bold alt">4</span><span class="font-medium leading-5">services migrated, no downtime</span></div>
  </div>
</div>

<!--
Two dependencies:
- Config in: the Executor mapped the config service's fields one by one. Now it forwards one JSON document to the crawler untouched.
- Results out: results were tagged through another team's data-model library and sent as one untyped blob. Now each result is a typed item in our own contract.

What I did: wrote the design decision record (options compared by memory cost and maintenance), changed the shared contract, released a new major version of the plugin API, Scheduler validates config and reports invalid config, Executor dropped both dependencies, Output Processor reads results by type from one table.

Rollout (expand/contract): 1) contract gets new fields, 2) consumer reads both formats, 3) producer switches, 4) old path removed after topic retention. Every step can be rolled back except the last.

Bonus: found and fixed a race condition that could start one streaming crawler twice.
-->

---

###### 02 · Isolation

# A plugin can't break the platform

<div class="grid grid-cols-2 gap-6 mt-2">

<div class="card">
  <div class="tag mb-3">Problem</div>
  <div class="text-sm leading-7">Crawler plugins are loaded into our service while it runs. When their libraries clashed with ours, we got problems that were <b>very hard to find</b> and needed <b>deep knowledge of JVM internals</b> to fix.</div>
</div>

<div v-click class="card hot">
  <div class="tag hot mb-3">Solution</div>
  <div class="text-sm leading-7">Each plugin runs in <b>its own sandbox</b>. Integration tests prove it. One execution path instead of two. The whole setup became <b>many times simpler</b>.</div>
</div>

</div>

<div v-click class="mt-3 text-sm muted">
The topic is complex, so I made a talk to help colleagues understand it:
<a href="https://antrayan.github.io/talks/one-class-two-classes/" target="_blank">One Class, Two Classes</a>
</div>

<div v-click class="card cool mt-4">
  <div class="tag alt mb-2" style="border-color:var(--noir-alt)">Result</div>
  <div class="text-lg font-medium leading-8">Library clashes are caught by tests, not in production, and there is one code path to maintain.</div>
</div>

<!--
Technical side: an isolating classloader. Plugin classes are loaded child-first, a short list of shared APIs comes from the platform.

What I did: extended isolation from scheduled to streaming crawlers, handled a review finding about service descriptors leaking through, wrote integration tests, refactored execution (made it much smaller after review feedback), removed the old plugin interface after all plugins migrated.
-->

---

###### 03 · Resilience

# Crawlers keep running when the UI is down

<div class="grid grid-cols-2 gap-6 mt-2">

<div class="card">
  <div class="tag mb-3">Problem</div>
  <div class="text-sm leading-7">Schedules came <b>only from the configuration UI system</b>. If it was down and our Scheduler restarted, <b>all schedules were lost</b> and no crawlers ran.</div>
</div>

<div v-click class="card hot">
  <div class="tag hot mb-3">Solution</div>
  <div class="text-sm leading-7">The Scheduler <b>saves the latest schedule</b> to cloud storage (S3). If the UI system is unavailable at startup, it <b>restores the last schedule</b> and keeps running crawlers on it.</div>
</div>

</div>

<div v-click class="card cool mt-6">
  <div class="tag alt mb-2" style="border-color:var(--noir-alt)">Result</div>
  <div class="text-lg font-medium leading-8">An outage of the UI system no longer stops data collection.</div>
</div>

<!--
Like a phone that keeps your contacts offline: the network is gone, but you can still call.

Related fix: if the lock cache is down, the Scheduler now still schedules crawlers (fail-open). A rare duplicate run is accepted; a missed run is not.
-->

---

###### 04 · Observability

# We see where data gets slow

<div class="grid grid-cols-2 gap-6 mt-2">

<div class="card">
  <div class="tag mb-3">Problem</div>
  <div class="text-sm leading-7">We have <b>many data consumers</b>, each receiving data in its own form. We were <b>blind</b> to how, and how fast, data reached each of them.</div>
</div>

<div v-click class="card hot">
  <div class="tag hot mb-3">Solution</div>
  <div class="text-sm leading-7"><b>One standard latency metric</b> for every consumer plus end-to-end. Dashboards for the most important service were <b>rebuilt from scratch</b> to show only what matters.</div>
</div>

</div>

<div v-click class="card cool mt-6">
  <div class="tag alt mb-2" style="border-color:var(--noir-alt)">Result</div>
  <div class="text-lg font-medium leading-8">We see exactly where we are slow and are fixing those spots, and problems are found much faster.</div>
</div>

<!--
Before: separate metrics for 2 of 4 delivery targets, different names, no percentiles.

After: one timer per delivery target plus one end-to-end timer per message, all with percentiles.
-->

---
layout: statement
---

###### 2026 in one line

# Simpler, safer, <span class="accent">visible</span>

<div class="grid grid-cols-4 gap-3 mt-8 text-sm text-left">
  <div class="card cool"><span class="alt font-bold">01</span> fewer dependencies on other teams</div>
  <div class="card cool"><span class="alt font-bold">02</span> plugins can't break the platform</div>
  <div class="card cool"><span class="alt font-bold">03</span> schedules survive outages</div>
  <div class="card cool"><span class="alt font-bold">04</span> we see where data gets slow</div>
</div>

<blockquote class="mt-10 text-left mx-auto max-w-xl">
"Simplicity is prerequisite for reliability." — Edsger W. Dijkstra
</blockquote>

<div class="mt-6 muted">Thank you</div>

<!--
Short summary of the year for the self review: one result per story.
-->
