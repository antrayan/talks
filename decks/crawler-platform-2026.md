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

Four stories: what was broken, what I changed, what it gave us

<div class="mt-12 flex gap-3">
  <span class="tag hot">Decoupling</span>
  <span class="tag">Isolation</span>
  <span class="tag">Resilience</span>
  <span class="tag">Observability</span>
</div>

<!--
Goal of the talk: show the four pieces of work with the biggest impact this year.

For each story: the problem in one sentence, what I did, what it gives the team. No code — just the shape of the change and the risk we avoided.
-->

---

###### Context

# The platform in 30 seconds

```mermaid {scale: 0.85}
flowchart LR
  scheduler[Scheduler] -->|run request| kafkaIn[(Kafka)]
  kafkaIn --> executor["Executor<br/>runs crawler plugins"]
  executor -->|results| kafkaOut[(Kafka)]
  kafkaOut --> processor[Output Processor]
  processor --> targets["4 output targets<br/>pipelines, storage, email"]
```

<div v-click class="grid grid-cols-3 gap-4 mt-8 text-sm">
  <div class="card"><div class="card-title">Scheduler</div><div class="card-sub">decides <b>when</b> a crawler runs</div></div>
  <div class="card hot"><div class="card-title">Executor</div><div class="card-sub">loads a crawler plugin and <b>runs</b> it</div></div>
  <div class="card"><div class="card-title">Output Processor</div><div class="card-sub">delivers results <b>where</b> they belong</div></div>
</div>

<div v-click class="aside">
Think of a kitchen: Scheduler takes orders, Executor cooks, Output Processor delivers. Each story fixes one of them.
</div>

<!--
Crawler plugins are written by several teams and loaded into the Executor at runtime.

Everything talks over Kafka, so any contract change touches at least two services that are deployed separately.
-->

---

###### Agenda

# Four stories

<div class="grid grid-cols-2 gap-5 mt-4">

<div v-click class="card hot">
  <div class="tag hot mb-2">01 · Decoupling</div>
  <div class="card-title">The Executor stops knowing other teams' systems</div>
  <div class="card-sub mt-1">config in, typed results out</div>
</div>

<div v-click class="card">
  <div class="tag mb-2">02 · Isolation</div>
  <div class="card-title">Plugins can't break the host</div>
  <div class="card-sub mt-1">classloader isolation + one execution path</div>
</div>

<div v-click class="card">
  <div class="tag mb-2">03 · Resilience</div>
  <div class="card-title">Scheduling survives lock outages</div>
  <div class="card-sub mt-1">fail-open instead of fail-silent</div>
</div>

<div v-click class="card">
  <div class="tag mb-2">04 · Observability</div>
  <div class="card-title">One way to measure latency</div>
  <div class="card-sub mt-1">all targets, with percentiles</div>
</div>

</div>

<!--
Story 1 is the biggest: it spans four services and two dependencies. The rest are smaller but each closes a real operational risk.
-->

---
layout: statement
---

###### Story 01 · Decoupling

# The Executor knew<br><span class="accent">too much</span>

<div v-click class="mt-10 text-lg muted leading-9">
about the config service on the way <b>in</b><br>
about another team's data models on the way <b>out</b>
</div>

<!--
Two separate dependencies, same symptom: a change somewhere else forced a change in the Executor.
-->

---

###### Story 01 · Before / after

# Two dependencies, both gone

<div class="grid grid-cols-2 gap-6 mt-2">

<div>
  <div class="tag mb-3">Before</div>
  <div class="card mb-3">
    <div class="card-title">Config in</div>
    <div class="card-sub">mapped <b>field by field</b>: a new crawler setting meant changes in the contract, Scheduler and Executor</div>
  </div>
  <div class="card">
    <div class="card-title">Results out</div>
    <div class="card-sub">tagged through <b>another team's data-model library</b>, sent as one untyped blob — the consumer guessed types</div>
  </div>
</div>

<div v-click>
  <div class="tag hot mb-3">After</div>
  <div class="card hot mb-3">
    <div class="card-title">Config in</div>
    <div class="card-sub">passed to the crawler <b>as-is</b>; the Executor doesn't read it</div>
  </div>
  <div class="card hot">
    <div class="card-title">Results out</div>
    <div class="card-sub">every result is a <b>typed item</b>; the consumer reads it by type</div>
  </div>
</div>

</div>

<div v-click class="aside">
Like a post office: it shouldn't open the parcel to deliver it — the label is enough.
</div>

<!--
Config: the Executor used to hand-pick fields. Now it forwards one JSON document, so new settings flow through without code changes.

Results: the only reason we needed the other team's library was to write a type tag. Now the type is part of our own contract.
-->

---

###### Story 01 · What I did

# Contract first, then four services

<v-clicks>

- Wrote the **design decision record**, compared options by memory cost and maintenance, answered review concerns
- Changed the **shared message contract**: config as a document, results as typed items
- Updated the **plugin API** in a stable major release
- **Scheduler** validates the config and reports invalid config clearly instead of failing later
- **Executor** dropped both external dependencies and serializes results only when sending
- **Output Processor** reads results by type from one lookup table
- Found and fixed a **race condition** that could start one streaming crawler twice

</v-clicks>

<!--
Decision record: the first proposal kept results as parsed JSON trees. Review pointed out the memory cost; the accepted option serializes each result only at send time.

Race condition: two simultaneous start requests could both pass the "is it running?" check. Fixed by making the start path exclusive.
-->

---

###### Story 01 · Shipping it

# Expand, then contract

<div class="flow mt-6 text-sm">
  <div v-click class="card"><div class="card-sub">step 1</div><div class="card-title">Contract</div><div class="card-sub mt-1">new fields added, old ones deprecated</div></div>
  <div v-click class="arrow">→</div>
  <div v-click class="card"><div class="card-sub">step 2</div><div class="card-title">Consumer</div><div class="card-sub mt-1">reads <b>both</b> formats</div></div>
  <div v-click class="arrow">→</div>
  <div v-click class="card hot"><div class="card-sub">step 3</div><div class="card-title">Producer</div><div class="card-sub mt-1">switches to the new format</div></div>
  <div v-click class="arrow">→</div>
  <div v-click class="card"><div class="card-sub">step 4</div><div class="card-title">Cleanup</div><div class="card-sub mt-1">old path removed after retention</div></div>
</div>

<div v-click class="grid grid-cols-2 gap-5 mt-10">
  <div class="card cool"><div class="card-title">Zero downtime</div><div class="card-sub">at every step the running producer and consumer understand each other</div></div>
  <div class="card cool"><div class="card-title">Safe rollback</div><div class="card-sub">any step except the last one can be reverted on its own</div></div>
</div>

<!--
Each step is a separate merge and a separate deploy, in this order.

Step 4 waits until the topic retention has passed, so no message in the old format is left to read.
-->

---
layout: statement
---

###### Story 01 · Impact

<div class="grid grid-cols-3 gap-6 text-left">

<div v-click class="card hot">
  <div class="text-5xl font-bold accent">0</div>
  <div class="card-sub mt-2">code changes in Executor and Scheduler for a new crawler setting</div>
</div>

<div v-click class="card">
  <div class="text-5xl font-bold">2</div>
  <div class="card-sub mt-2">external dependencies removed from the Executor</div>
</div>

<div v-click class="card">
  <div class="text-5xl font-bold">4</div>
  <div class="card-sub mt-2">services migrated in a backward-compatible order</div>
</div>

</div>

<div v-click class="mt-10 text-lg muted">The message contract between services is now explicit and typed.</div>

<!--
The practical effect: other teams can evolve their models and their config without waiting for us.
-->

---

###### Story 02 · Isolation

# Plugins can't break the host

<div class="grid grid-cols-2 gap-6 mt-2">

<div>
  <div class="tag mb-3">Problem</div>
  <div class="card">
    <div class="card-sub">Crawler plugins are loaded into the Executor at runtime. A plugin with its own library versions could <b>clash</b> with the platform's — and the execution code had separate legacy and new paths everywhere.</div>
  </div>
</div>

<div>
  <div class="tag hot mb-3">What I did</div>
  <v-clicks>

  - Extended isolation from scheduled to **streaming** crawlers
  - Handled a review finding about **service descriptors** leaking through
  - **Integration tests** that prove a plugin can't override platform libraries
  - Refactored execution; **simplified it after review** feedback
  - Removed the **old plugin interface** once all plugins migrated

  </v-clicks>
</div>

</div>

<div v-click class="aside">
<b>Impact:</b> one execution path instead of two, and plugin dependency clashes are caught by tests, not by production.
</div>

<!--
Isolation: each plugin gets its own classloader; only a short list of shared APIs comes from the platform.

Review feedback: the first refactoring introduced too many new types. I cut it down and kept only the parts that made the flow clearer. Smaller won.
-->

---

###### Story 03 · Resilience

# Scheduling survives lock outages

<div class="mt-2 text-sm">
  <div class="tag mb-2">Before</div>
  <div class="flow">
    <div class="card"><div class="card-title">Lock cache down</div></div>
    <div class="arrow">→</div>
    <div class="card"><div class="card-title">Lock error</div></div>
    <div class="arrow">→</div>
    <div class="card"><div class="card-title faint">Nothing scheduled</div></div>
  </div>
</div>

<div v-click class="mt-6 text-sm">
  <div class="tag hot mb-2">After · fail-open</div>
  <div class="flow">
    <div class="card"><div class="card-title">Lock cache down</div></div>
    <div class="arrow">→</div>
    <div class="card"><div class="card-title">Logged + measured</div></div>
    <div class="arrow">→</div>
    <div class="card hot"><div class="card-title">Crawlers still run</div></div>
  </div>
</div>

<div v-click class="mt-8 text-xl">
A duplicate run is <span class="muted">acceptable</span>. A missed run is <span class="accent">not</span>.
</div>

<div v-click class="aside">
<b>Impact:</b> a failure of the lock backend no longer stops all scheduling.
</div>

<!--
The lock only prevents two Scheduler instances from sending the same run. Losing it costs a possible duplicate; losing scheduling costs missing data.

"Lock is taken" and "lock backend is broken" are now treated differently: the first still skips, the second runs anyway.
-->

---

###### Story 04 · Observability

# One way to measure latency

<div class="grid grid-cols-2 gap-6 mt-2">

<div>
  <div class="tag mb-3">Before</div>
  <div class="card">
    <div class="card-sub">Separate metrics for <b>2 of 4</b> output targets, different names, <b>no percentiles</b>. Storage and email weren't measured at all.</div>
  </div>
</div>

<div v-click>
  <div class="tag hot mb-3">After</div>
  <div class="card hot">
    <div class="card-sub">One timer <b>per output target</b> plus one <b>end-to-end</b> timer for the whole message, all with percentiles.</div>
  </div>
</div>

</div>

<div v-click class="aside">
<b>Impact:</b> comparable dashboards for all 4 targets — we can see which one is slow, not just that something is.
</div>

<!--
Per-target: how long from reading the message to delivering it to that target.

End-to-end: until all work for the message is finished, including the steps that are not delivery targets.
-->

---

###### Takeaways

# What I learned

<v-clicks>

1. **Model data first, but keep it small.** Review feedback taught me that fewer types win.
2. **Expand/contract is the default** for any contract change between services.
3. **Fail-open vs fail-closed is a business decision**, not a technical one.

</v-clicks>

<!--
1: data-oriented design helped, but the version that shipped was the smaller one.
2: every contract change this year went through the same four steps — it became routine.
3: the right answer for the lock came from asking "what does a missed run cost?", not from the code.
-->

---
layout: statement
---

# Questions?

<div class="mt-6 muted">four stories · one platform · zero downtime</div>

<!--
Likely questions:

Q: Why not one big release instead of four steps?
A: Services deploy independently; a big bang would leave a window where producer and consumer disagree.

Q: Can the duplicate runs from fail-open cause harm?
A: It only happens while the lock backend is down, and an extra run costs less than missing data. This trade-off was agreed in the ticket.
-->
