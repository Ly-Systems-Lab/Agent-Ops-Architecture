# Agent-Ops-Architecture

**A distributed agent-orchestration specification: crossing the digital–physical boundary — one person, commanding a team of agents, driving countless physical nodes.**

🔗 **The AO system** · [🔭 Blueprint (this repo)](https://github.com/Ly-Systems-Lab/Agent-Ops-Architecture) · [🧠 Control plane · Nexus](https://github.com/Ly-Systems-Lab/Agent-Ops-Nexus) · [🔌 Data plane · Edge-Hub](https://github.com/Ly-Systems-Lab/Agent-Ops-Edge-Hub)

This repository is the **blueprint** of the AO system. It contains **documentation plus a static showcase site — no code**.
It answers *why the system is shaped this way*, not *how to install it*.

> 📄 The detailed documents are written in Chinese (the primary audience).
> This page is a one-screen English summary.

---

## The AO system

| Repository | Plane | In one sentence | Status |
|---|---|---|---|
| **This repo** · [`Agent-Ops-Architecture`](https://github.com/Ly-Systems-Lab/Agent-Ops-Architecture) | **Blueprint** | A distributed agent-orchestration spec: crossing the digital–physical boundary, plus the manifesto and the human-agent conventions | Public |
| [`Agent-Ops-Nexus`](https://github.com/Ly-Systems-Lab/Agent-Ops-Nexus) | **Control plane** · human ⇄ agent | Turns WeCom into an agent cockpit: streaming interaction, progress control, permission interception | Public |
| [`Agent-Ops-Edge-Hub`](https://github.com/Ly-Systems-Lab/Agent-Ops-Edge-Hub) | **Data plane** · agent ⇄ physical world | An MQTT-based edge bus that turns agent intent into real device actions | Public |

The control plane and the data plane are **fully decoupled** — they never call each other, they only share one set of conventions.

```
    human  ──chat──▶  [control plane]  ──▶  Agent  ──▶  [data plane]  ──▶  embodied nodes
```

---

## 🧩 Everything is a plug-in

**The core knows no vendor.** Platforms, agents and devices are plugged in, not hard-wired — and so is the model.

| Axis | What a "plug-in" is | Verified |
|---|---|---|
| **Platform** · human ⇄ agent entry | one platform adapter directory | WeCom / Feishu / Slack; DingTalk's official CLI as an execution surface |
| **Agent** · brain | six runner adapter points | Claude Code / Codex / OpenCode / DeepSeek Harness |
| **Device** · body | one adapter directory + one service unit + one ACL role | TV (HTTP) / panel (MQTT) / robot (async receipts) |
| **Model** · engine inside the brain | one config table + one switch | local ↔ cloud, switched from chat |

The test is one sentence: **to connect a new X, add one directory (or one config line); the core does not change.**

---

## 🌱 Our niche: an ecosystem inside the ecosystem

We build no new IM, no foundation model, no device and no protocol.
We build the **socket** that lets the existing ones find each other — so that WeCom, Feishu, Slack
and physical devices can all interoperate on a thin layer of gates and audit trails that stays ours.

> The four "what we don't build" decisions, with their costs, are in [docs/why.md](docs/why.md) (Chinese).

---

## 🎬 Demos

| What you'll see | Video |
|---|---|
| **Data plane** · One natural-language sentence drives three endpoint devices in sequence — 36 s | [▶ Watch](https://www.bilibili.com/video/BV18Zx86KEDT/) |
| **Control plane** · Send a request from your phone; the result lands on the local Windows machine, with task cards (allow / deny / live progress / context budget) and `/stop` | [▶ Watch](https://www.bilibili.com/video/BV1nY4w6kEiy) |
| **Control plane** · Multiple agents in one group (Claude Code / Codex / OpenCode / DSH …) plus a model-only Q&A seat (DeepSeek), across WeCom and Feishu | [▶ Watch](https://www.bilibili.com/video/BV1LBW167Epz) |
| **Control plane** · Hot-switching between three platforms (WeCom / Feishu / Slack) — another door, the same agent | [▶ Watch](https://www.bilibili.com/video/BV1U7WB6mEVD) |
| **Graceful degradation** · Circuit-breaker probe → direct fallback → self-recovery, with the device never noticing | [▶ Watch](https://www.bilibili.com/video/BV1UDh169E3s) |

🔭 **Online showcase** · [Understand it in a minute → why it is built this way → what we want to leave behind →](https://ly-systems-lab.github.io/Agent-Ops-Architecture/) (Chinese)

🖼️ **Screenshot gallery** · [Multi-device control receipts / local Windows work / scheduled pushes / group members / contract-mode SSH recovery / cross-device collaboration / commands overview (7 thumbnails, click to enlarge) →](docs/showcase/README.md)

💬 **Real user feedback** · [People who built it from the public docs and posted their receipts →](https://github.com/Ly-Systems-Lab/Agent-Ops-Nexus/blob/main/docs/feedback/README.md)
(control-plane receipts so far; the data-plane slot is reserved — if you are building a body for your AI, we'd love to hear from you!)

> 🌐 Videos and screenshot captions are in Chinese (the primary audience).

---

## What it solves

The AO system is **modular**: each plane stands alone, because the pain lives in a different place.

| Plane | Who it's for | What it replaces |
|---|---|---|
| **Control plane** · human ⇄ agent | You already run Claude Code / Codex on your own machine (**minimal loops verified on both Windows and Linux / Raspberry Pi**; direct, or through an API relay) — but the moment you leave the desk, that capability is stranded; reaching it from a phone through the official app is not always viable in every network or account environment. The control plane turns WeCom into its phone window: **if the machine can run it, the phone can reach it** — without touching your model setup, a public IP, or a dedicated server. | Staying at the desk; or a remote desktop / phone terminal into a black box that shows no step, no file, and no brake |
| **Data plane** · agent ⇄ physical world | Your agent wants hands: panels, robots, sensors. The data plane turns intent into **acknowledged** actions — per-device credentials, topic-scoped ACLs, idempotency + cooldown + honest timeouts; if the hub dies, devices **degrade instead of bricking**. | Putting the model on every device (not enough compute, dead when offline); or a pile of vendor apps with no single place to see and command them |
| **Both** | One sentence on the phone → the agent works in the digital world **and** acts in the physical one → the receipt lands back in **the same chat**. One audit trail throughout: who `@`-ed, what ran, whether the device moved. | Two islands: chat can command the agent, but the agent cannot command devices; devices have apps, but the agent cannot reach them |

**Why each plane stands alone:**

- 📱 Only want “command my computer (or a Raspberry Pi) from my phone”? Install the **control plane**; not a single device required.
- 🤖 Only want “an agent that commands devices”? Install the **data plane**; no WeCom required — any MQTT client with its own credentials can be the command source.
- 🌐 Want both? They **never call each other**; they only share one set of conventions.

> On the access barrier: availability of official clients under some network and account environments is a problem *outside* the capability itself — **we do not attempt to solve it**.
> The control plane does not reimplement a model client; it only puts the one already running on your machine behind a chat entry (Convention 4: use what the official provides).
> For people already running models on their own machine through an API relay, this is especially direct: **if it runs on the computer, it runs on the phone.**

> **It is a minimal loop, not a finished product.** Phone-remote-control of both Windows and Linux (Raspberry Pi) has been verified — including auto-start (Linux uses its own service manager, not our Windows script).
> **Bring an agent along to read and build with you**: hand it this set of conventions, let it fill in the platform-specific pieces (auto-start, single-instance, process-tree kill), and extend from there to fit your needs. **That is exactly what the Collaboration Manifesto means — humans own intent and boundaries; agents own retrieval and execution.**
> **That is also the point of open-sourcing the whole thing**: you don't need a universal product; you need a starting point that grows with you.

---

## The thesis

**AI is trapped in the digital world.** Model output is tokens, not actions.

There are two common replies, and both fall short:

- *Put the model on the device* → not enough compute, slow to iterate, dead when offline.
- *Expose a cloud API* → the device becomes a networked switch, with no local judgment and no fallback.

Both share the same wrong assumption: **intelligence and body must be the same thing.**

Our answer is to **decouple them**:

| Layer | Responsibility |
|---|---|
| **Cloud** | Model inference, complex planning, capability iteration |
| **Edge** | A concentrated brain (agents) plus an always-on hub (bus, adapters, alarms) |
| **End** | Distributed embodied nodes — panels, robots, sensors — each with a small local judgment of its own |

Three design principles:

1. 🧠 **Central brain, distributed bodies.** Compute is scarce; devices are cheap.
2. 📏 **Narrow channel, hard contract.** Frame caps, idempotent commands, cooldowns, honest timeouts — because physical actions cannot be rolled back.
3. 🛡️ **Graceful degradation, edge autonomy.** When the brain goes down, devices must keep doing what they already know how to do. **Continuity matters more than intelligence.**

The acceptance test is one sentence: **unplug the network — can the device still do the few things it already knows?**

---

## Documents

| Document | What it covers |
|---|---|
| [docs/why.md](docs/why.md) | Why this ecosystem exists — six mismatches of the current era |
| [docs/manifesto.md](docs/manifesto.md) | The Collaboration Manifesto |
| [docs/embodied-ai.md](docs/embodied-ai.md) | Crossing the Digital and Physical Boundary — the top-level design, plus §7 on where we believe general intelligence actually grows |
| [docs/agent-native-apps.md](docs/agent-native-apps.md) | Usable by people, usable by agents — four falsifiable criteria |
| [docs/architecture.md](docs/architecture.md) | Panorama: cloud/edge/end, star topology, role table, known limits |
| [docs/conventions.md](docs/conventions.md) | Five conventions and the interaction baseline |

> 📄 **Someone has already built one** → [external integration reports](https://github.com/Ly-Systems-Lab/Agent-Ops-Nexus/blob/main/docs/field-reports/README.md):
> OpenCode, Codex and DeepSeek Harness — with no knowledge of each other — each started from this same documentation
> and filled in the same six runner adapter points, each with its own answer.
> **"The conventions are portable" is not our claim; it is what they independently converged on.**

---

## What is actually built

Stated plainly, so the claim and the evidence are on the same page:

- ✅ Brain/body decoupling — running: panel and robot actions are dispatched over MQTT with two-way receipts.
- ✅ Contracted channel — frame caps, QoS 1 end-to-end, idempotent dedupe, cooldowns, concurrency gate, honest timeouts.
- ✅ Device isolation — mutual TLS, topic-scoped ACLs, one credential pair per device.
- 🟡 Edge autonomy — **partial**: device firmware and local entry points survive without the bus; automatic takeover after brain loss is not implemented.
- ✅ Heterogeneous onboarding — the third device type was added by copying an existing adapter, in half a day.
- ❌ Production-grade resilience — no redundancy, no SLA, no failure drills.

**This is an architecture position, not a production guarantee.**

---

## License

Documentation is licensed under **[CC BY 4.0](LICENSE)** — reuse, quote and adapt freely, **with attribution**.

Attribution: **Agent-Ops-Architecture · Ly-Systems-Lab** (with a link back to this repository).

**No code moat, by choice.** Connecting the whole digital and physical world is not a one-person job —
so the value we keep is not a piece of implementation, but **how many people use these conventions, and how deeply**.

---

> For everyone brave enough to rebuild their own workflow in the age of AI.