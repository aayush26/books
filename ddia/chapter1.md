# DDIA — Chapter 1

## Reliable, Scalable, Maintainable Applications (1-Page Interview Revision)

---

## What is a Data-Intensive Application?

Applications where **data size, data movement, and data complexity** dominate — not CPU.

**Common building blocks**

* Database
* Cache
* Search index
* Stream processing
* Batch processing

> Modern systems combine multiple of these, not just one.

---

## Reliability

**Definition:**
A system is *reliable* if it continues to work **correctly**, even when things go wrong.

### Faults vs Failures

* **Fault** → component deviates from expected behavior
* **Failure** → system stops providing correct service

> Faults are inevitable. Failures are preventable.

### Types of Faults & Mitigation

* **Hardware faults** (disk, network)
  → replication, redundancy
* **Software faults** (bugs, leaks, cascading failures)
  → isolation, monitoring, restarts
* **Human errors** (misconfig, bad deploys)
  → automation, safe defaults, fast rollback

**Mindset:**
Design for failure, detect early, recover fast.

---

## Scalability

**Definition:**
Ability to handle increased load **without disproportionate performance degradation**.

### Describe Load Before Scaling

Examples:

* Requests/sec
* Active users
* Data volume
* Read/write ratio

> You can’t scale what you can’t measure.

### Performance Metrics

* **Throughput** — work per unit time
* **Latency** — response time
  Measure latency using **percentiles (p95, p99)**, not averages.

### Scaling Strategies

* **Vertical scaling** — bigger machines (simple, limited)
* **Horizontal scaling** — more machines (complex, elastic)

> Scalability is always workload-dependent.

---

## Maintainability

Optimizing systems for **humans**, not just machines.

### Three Pillars

1. **Operability**
   Easy to run, monitor, debug, and recover in production.
2. **Simplicity**
   Reduce accidental complexity via clear abstractions.
3. **Evolvability**
   Ability to change system safely as requirements evolve.

---

## Key Interview Takeaways

* There is **no perfect system**, only explicit trade-offs
* Design choices impact:

  * Reliability
  * Scalability
  * Maintainability
* Good system design:

  * Assumes failures
  * Measures before optimizing
  * Prioritizes clarity and operability
  * Accepts that requirements will change

---

### One-Line Summary

> *Designing data-intensive systems is about managing trade-offs under failure, growth, and human constraints.*
