# k8s-worksheet

[![Kubernetes Internals Worksheet](.github/book-card.png)](https://ssudake.com/books/k8s-worksheet/)

**Kubernetes Internals Worksheet** — a flow-first prep guide for senior, staff, and principal-level interviews on Kubernetes internals.

[![Latest release](https://img.shields.io/github/v/release/sanketsudake/k8s-worksheet)](https://github.com/sanketsudake/k8s-worksheet/releases/latest)
[![PDF downloads](https://img.shields.io/github/downloads/sanketsudake/k8s-worksheet/total?label=PDF%20downloads)](https://github.com/sanketsudake/k8s-worksheet/releases)
[![License](https://img.shields.io/github/license/sanketsudake/k8s-worksheet)](LICENSE)

**[Read online](https://ssudake.com/books/k8s-worksheet/)** · **[Download the PDF](https://github.com/sanketsudake/k8s-worksheet/releases/latest/download/kubernetes-internals-worksheet.pdf)** · [all releases](https://github.com/sanketsudake/k8s-worksheet/releases)

## How to use this edition

The source covers **Kubernetes v1.38**.
Start with a pod manifest and follow one request before you study each component.

| Goal | Reading order | Check your understanding |
|---|---|---|
| Trace a pod | [Flow 1](chapters/ch01.md#flow-1-what-happens-when-you-run-kubectl-apply) → [Flow 5](chapters/ch03.md#flow-5-what-happens-when-a-pod-is-created-and-a-node-is-chosen) → [Flow 8](chapters/ch04.md#flow-8-what-happens-when-a-pod-goes-from-created-to-running-master-flow) → [Flow 23](chapters/ch07.md#flow-23-what-happens-when-a-pod-becomes-ready-endpoint-propagation) | Try the read-only readiness exercise after Flow 8. |
| Write a controller | Chapters 2, 5 and 6 | Find the bugs in the three Go examples before reading the fixes. |
| Diagnose a startup failure | Chapters 3, 4 and 7–9 | Name the last successful step and the next object or log to inspect. |
| Make a platform decision | Chapters 10–12 | Use the failure matrix, then write the one-page strategy before reading the example. |

For each route, answer one question aloud.
Use [Appendix C](chapters/appendices.md#appendix-c--answer-quality-rubric) to score it.
Return the next day and draw the flow from memory.

## Chapters

**Part A — Foundations & control plane internals**

- [Chapter 1 — Architecture Big Picture](chapters/ch01.md)
- [Chapter 2 — API Server & etcd Internals](chapters/ch02.md)
- [Chapter 3 — Scheduler Internals](chapters/ch03.md)
- [Chapter 4 — Kubelet, Pods & the Node](chapters/ch04.md)

**Part B — Controllers**

- [Chapter 5 — Controller Fundamentals](chapters/ch05.md)
- [Chapter 6 — Writing Controllers Well](chapters/ch06.md)

**Part C — Standards & extension interfaces**

- [Chapter 7 — Networking & CNI](chapters/ch07.md)
- [Chapter 8 — Storage & CSI](chapters/ch08.md)
- [Chapter 9 — Runtime & Device Standards: CRI, Device Plugins, DRA](chapters/ch09.md)

**Part D — Operating at scale**

- [Chapter 10 — Scalability, Resiliency & System Design](chapters/ch10.md)

**Part E — Judgment at principal scale**

- [Chapter 11 — Fleet, Platform & Economics](chapters/ch11.md)
- [Chapter 12 — Design Judgment: Lineage, Frontier & Capstones](chapters/ch12.md)

**Reference**

- [Appendices](chapters/appendices.md)
- [The 30 flows](FLOWS.md)

If the worksheet helps your prep, a ⭐ helps others find it — and watching releases gets you new chapters as they land.

## Contributing

Build instructions, the writing contract, and the diagram size gate are in [CONTRIBUTING.md](CONTRIBUTING.md).
