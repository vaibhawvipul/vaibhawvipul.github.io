---
layout: about
description: Vipul Vaibhaw, founding engineer at Pre6.ai. I built the first product solo, own the early P&L, lead engineering, and write geometry and GPU code in Rust.
---

I'm a founding engineer at [Pre6.ai](https://pre6.ai/). We build AI for manufacturers: software that reads drawings and 3D models the way an engineer does, then helps with the quoting, planning and quality work that follows.

I joined in November 2024 and built the first version of the product on my own, from the initial architecture to production, then brought on our first alpha and beta customers. The job has grown with the company. Today I'm responsible for three things: the business around our products, the engineering team, and the core technology.

## What I do

**Product and business.** I own the early P&L for our products. That means pricing, customer discovery, production deployments, usage growth and revenue expansion. I work directly with customers on pilots, demos and live deployments, and what I learn there decides what we build next. [Costing](https://pre6.ai/costing/) is one of those products. A manufacturer uploads a CAD model and gets back what the part will cost to make, and why.

**Team.** I lead engineering across architecture, development and production delivery, and I hire and mentor the early engineering team. I've written about how I think about it: [building tech teams](/2025/03/03/Building-tech-teams-for-future.html), [hiring engineers who ship kernels](/2025/04/22/How-to-Hire-Engineers-Who-Ship-Kernels.html) and [shipping deep tech that customers can trust](/2025/07/11/Product-Thinking-Deep-Tech.html).

**Technology.** I own the core architecture: distributed compute, data pipelines and model execution. I still write code too, mostly geometry and simulation in Rust, with the heavy parts on the GPU.

I like the whole path: reading the mathematics until I understand the method, implementing it so it survives real inputs, profiling it until it's quick, and then watching a customer use it and pay for it. That last step matters most. Good systems come from tight feedback loops with real users, not grand upfront designs.

Before this I built data pipelines and a distributed SQL query engine. I've been programming since I was 9, and shipping professionally since 2017.

Philosophy: [Unix](https://en.wikipedia.org/wiki/Unix_philosophy) + [TIGER_STYLE](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) + [Hard-Mode Rust](https://matklad.github.io/2022/10/06/hard-mode-rust.html). No bloat.

## Open source

Things I've built:

- [raft-rs](https://github.com/spacewalkhq/raft-rs) - an async Raft implementation in Rust that repairs corrupted logs from its peers.
- [taper](https://github.com/vaibhawvipul/taper) - a small neural network library in Rust, with every gradient checked against finite differences.
- [First Steps Towards Deep Learning](https://github.com/vaibhawvipul/First-steps-towards-Deep-Learning) - an open source book.

Things I've contributed to:

- [Apache DataFusion Comet](https://github.com/apache/datafusion-comet/pulls?q=is%3Apr+is%3Amerged+author%3Avaibhawvipul) - Spark-compatible casts and Parquet schema fixes.
- [ParadeDB](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Avaibhawvipul+org%3Aparadedb) - a regex tokenizer and connection eviction.
- Smaller patches to Arroyo, SGLang and Iceberg-rust.

## Mathematics

I have a mathematics degree, but I'm not a mathematician. I just can't leave it alone. It started with [trying to understand Fermat's Last Theorem](/2025/11/25/I-tried-to-understand-FLT.html), which led to [the upper half-plane](/2025/12/30/FLT-helped-me-find-upper-planes.html), [hyperbolic geometry](/2026/05/07/Hyperbolic-Geometry-part-1.html) and [exotic 4-manifolds](/2026/07/15/Exotic-Phenomena-in-Dimension-4.html). The long-term goal is to read Maryam Mirzakhani's work and follow it.

## Teaching

I was visiting faculty at [Fergusson College](https://fergusson.edu/), and I speak at Rust meetups in Pune, Bangalore and Mumbai.

## Background

Mathematics degree (University of Pune), PG Diploma in AI/ML (IIIT Bangalore).

## Get in touch

If you're a founder or an investor working on deep tech, or you want to talk about geometry, simulation, Rust or mathematics, write to me: vaibhaw [dot] vipul [at] gmail [dot] com
