# Genesis-algebra (umbrella)

This repository provides the **umbrella overview** and **dual whitepaper** for the algebra layer of the **Genesis v2 project**.  
It connects the two algebraic components:

- [GGA — Genesis General Algebra](https://github.com/drazenco/GGA)  
- [GAA — Genesis Agent Algebra](https://github.com/drazenco/GAA)  

---

## 📌 Context — Genesis v2

Genesis v2 is an open framework for **AI-native memory**, designed to be:
- Deterministic  
- Auditable  
- Privacy-first (consent by design)  
- Compatible with regulation (GDPR / AI Act)  

It consists of four cooperating layers:
- **L — Language (GMQL):** declarative memory query language (“SQL for memory”)  
- **E — Engine (LifeDB):** execution kernel (drivers for SQL/NoSQL/vector backends)  
- **R — Rosetta:** consent, privacy, and policy enforcement  
- **D — Drivers:** connectors for storage backends  

On top of this kernel, **algebra modules** formalize operations:

- **GGA** = the general memory calculus (STORE, FORGET, CONSENT, SNAPSHOT, LOG).  
- **GAA** = the specialization for AI agents (adds RECALL, SUMMARY, CHECK, PIPE, PAR, SET, GET, and closed-loop Γ).  

---

## 📑 What’s in this repo

- **[WHITEPAPER_v0_1.md](./WHITEPAPER_v0_1.md)** — dual whitepaper (v0.1 public draft)  
  - Part I: GGA (general algebra)  
  - Part II: GAA (agent algebra)  
  - Comparison table and ASCII diagrams  
- Overview of the relationship between [Genesis-v2](https://github.com/drazenco/Genesis-v2), GGA, and GAA  
- Links to the dedicated repos:  
  - [Genesis-v2](https://github.com/drazenco/Genesis-v2) — main project  
  - [GGA](https://github.com/drazenco/GGA) — general algebra module  
  - [GAA](https://github.com/drazenco/GAA) — agent algebra module  

---

## 🚀 Status

- GGA & GAA: **v0.1 public draft** (first historical release)  
- Genesis-v2: **Developer Preview** (kernel and GMQL engine)  

This repo serves as the **entry point** for anyone exploring the algebraic layer of Genesis v2.




