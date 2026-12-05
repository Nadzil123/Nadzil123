# 👋 Hi, I'm Nadzil

**Developer | Programming Languages, Games, Applications, AI, Porting & Low-Level Systems**

I'm the creator and maintainer of the **NolQu Ecosystem** and the creator of **NolQu-L**, an experimental systems programming language developed within that ecosystem.

I enjoy exploring how software works—from readable high-level code down to machine instructions—and turning ideas into projects. Beyond compilers, I love creating **games on Roblox and other platforms**, building **applications**, exploring **artificial intelligence (AI)**, exploring **software porting, rewriting, source-to-source compilation, and driver development**, and **modding Minecraft and other games or software**. My personal interests go beyond the projects maintained under NolQuDev.

> **NolQu — Quality built on a strong foundation.**

---

## 🌐 NolQu Ecosystem

**NolQu is a technology ecosystem, not a single project.** Its long-term vision brings together programming languages, compilers, system software, developer tools, and libraries while allowing each project to serve its own purpose.

The ecosystem is **under development**. The technologies listed in its broader vision are goals, not all completed products.

**Official development:** [NolQuDev](https://github.com/NolQuDev)

---

## 🚀 Main Language Project — NolQu-L

**[NolQu-L](https://github.com/NolQuDev/NolQu-L)** is an experimental systems programming language guided by the **Nine Pillars of NolQu-L**.

It aims to offer two complementary programming paths within one language:

- **Systems Programming:** readable, straightforward code and practical abstractions for everyday systems work.
- **Assembly-Level Systems Programming:** optional explicit, target-specific machine control when low-level work calls for it.

The two paths are designed to share a language and type system; they are **not** separate languages. Full assembly-level facilities are a **long-term design target**.

> **Readable by default. Close to the machine when needed.**

### 🧭 Nine Pillars

1. **Simplicity** — Avoid unnecessary complexity.
2. **Readability** — Make intent and program flow clear.
3. **Close to the Machine** — Keep machine behavior and costs understandable.
4. **Complex Inside, Simple Outside** — Let the implementation carry avoidable complexity.
5. **NolQu-L Safety** — Pursue explicit memory and resource safety.
6. **Clear Error Handling** — Provide actionable diagnostics.
7. **Test Before Merge** — Verify changes and protect against regressions.
8. **Stability Without Blocking Evolution** — Preserve compatibility without freezing bad decisions.
9. **Impact-Driven Optimization** — Measure benefits before adding complexity.

### 🏗️ Compiler and Bootstrap

The canonical compiler bootstrap is designed to grow from auditable **Linux x86-64 machine bytes**, without using an external host-language compiler as a hidden canonical stage.

| Milestone | Status |
| --- | --- |
| Machine-Level Foundation | ✅ Implemented |
| Stage 0 | ✅ Implemented |
| Bootstrap Compiler (B0) | ✅ Implemented |
| Core Compiler (C0.40) | 🧪 Experimental subset |
| Full NolQu-L Compiler | 🚧 Planned |
| Self-Hosting Compiler | 🚧 Not yet achieved |
| Verified Compiler | 🚧 Long-term goal |

The C0.40 frontend/backend can compile a bounded subset into native **Linux x86-64 ELF** executables. It includes functions, control flow, checked integer and byte operations, basic I/O, and experimental `unsafe` blocks for specific native operations.

### 🛡️ NolQu-L Safety

NolQu-L Safety is designed around three modes:

- **Balanced** — Intended default, balancing safety, flexibility, and performance.
- **Safe** — Intended to maximize available safety verification.
- **Unsafe** — Intended for explicitly bounded low-level responsibilities.

**Current status:** experimental `unsafe` blocks exist in canonical Core; the complete three-mode safety model, ownership/lifetime checking, and Full Compiler are **not yet implemented**.

**Project repository:** https://github.com/NolQuDev/NolQu-L

---

## 📜 Development Journey

My programming-language journey began with **Nolqu**, an earlier C/C++-based interpreter and bytecode-VM project. The work evolved through **NolquASM** into the redesigned **NolQu-L** language and its machine-level bootstrap approach.

This is a long-term engineering effort. I'm exploring not just how to make a language execute code, but how to make its compiler understandable, testable, reproducible, and trustworthy.

---

## 🎮 What I Enjoy Building & Exploring

NolQu-L is an important project to me, but **my personal GitHub is not limited to NolQuDev or the NolQu Ecosystem**. I enjoy exploring different areas of software and technology, including:

- **Game development** — creating games in **Roblox** and on other platforms.
- **Game and software modding** — experimenting with **Minecraft mods** and modifications for other games and software.
- **Application development** — building apps, utilities, and useful software.
- **Artificial intelligence (AI)** — learning, experimenting, and creating AI-related projects.
- **Software porting and rewriting** — manually adapting or reimplementing software across languages and platforms, not limited to C.
- **Source-to-source compilation (transpiling)** — experimenting with tools that translate code automatically from one programming language to another.
- **Driver development** — learning about device drivers, hardware interfaces, and operating-system internals.
- **Systems and low-level programming** — understanding how software works close to the hardware.

These are **my personal interests and projects**, not a list of finished or officially released NolQu products.

## 🧠 Interests

- Programming language design and compiler engineering
- Assembly and machine-level programming
- Systems programming, operating systems, and runtimes
- Software security and memory safety
- Software architecture and virtual machines
- Game development (Roblox and beyond)
- Application development
- Artificial intelligence and AI experimentation
- Cross-language software porting and rewriting
- Transpilers and source-to-source compilers
- Device drivers, kernel internals, and hardware interfaces
- Minecraft and other game/software modding
- Roblox scripting and game tools

---

## 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Nadzil123&show_icons=true&theme=tokyonight)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Nadzil123&layout=compact&theme=tokyonight)

---

## 🌐 Links

- **NolQuDev Organization:** https://github.com/NolQuDev
- **NolQu-L Main Project:** https://github.com/NolQuDev/NolQu-L
- **Personal GitHub:** https://github.com/Nadzil123

---

⭐ Thanks for visiting my profile!

*Building technology from a strong foundation, one verified step at a time.*
