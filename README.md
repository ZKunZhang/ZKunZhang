# Hi, I'm Zhaokun Zhang 👋

I'm a senior frontend developer working with **Vue, React, and TypeScript**. I build tools that help developers inspect a design, manage coding agents, and trace research back to its sources.

I also like taking frontend frameworks apart. I’ve written small implementations of [Vue Router](https://github.com/ZKunZhang/Code-Vue-Router), [Vuex](https://github.com/ZKunZhang/Code-Vuex), and [Promises](https://github.com/ZKunZhang/CodePromise) to explore how nested routes, shared state, and asynchronous chains work.

## 🌐 Open source contributions

| Project | What I've worked on |
| --- | --- |
| **[Vue Core](https://github.com/vuejs/core)** | Proposed fixes for redundant computed updates in development and crashes during prop validation. |
| **[VueUse](https://github.com/vueuse/vueuse)** | Added Vue Vapor support to `provideLocal` and `injectLocal` for sharing state across components. |
| **[RAGFlow](https://github.com/infiniflow/ragflow)** | Improved PDF and JSON Lines parsing and fixed how saved search apps select a reranking model. |
| **[WeKnora](https://github.com/Tencent/WeKnora)** | Proposed ways to manage uploaded documents and see which ones informed a chat answer. |
| **[Cherry Studio](https://github.com/CherryHQ/cherry-studio)** | Improved image previews, copying chat replies, and localization across the app. |
| **[DS-Bot](https://github.com/Fei-Craft/DS-Bot)** | Added regression coverage for how the bot preserves session history during recovery. |

## Selected projects

### [Codex Workbench](https://github.com/ZKunZhang/codex-workbench) · React, TypeScript, Node.js

The workbench shows **which coding sessions need attention** by putting pending approvals, unanswered questions, and errors at the top of one local dashboard.

It connects to the Codex App Server and uses the existing login and permissions. Opening a past session keeps it read-only until I explicitly reconnect. I can review what happened without restarting the task.

### From Figma to the browser · Chrome extensions

I built two tools for opposite ends of a UI review.

- **Before coding**, [Figma Node Inspector](https://github.com/ZKunZhang/figma-node-inspector) turns copied layers into a node tree and exports CSS properties as JSON, without a Figma API token.
- **After coding**, [Overlay Align](https://github.com/ZKunZhang/Overlay-Align) places the design over the live page. I can line it up one pixel at a time, lock it in place, and still interact with the page underneath.

### [SourceBrief](https://github.com/ZKunZhang/sourcebrief) · Python

A command-line tool that combines local notes and Hacker News results into a brief with numbered citations. When two entries share a URL, it keeps the local notes. If the search fails, it flags the failure and still produces a brief from the available local material.

### [码栈](https://github.com/ZKunZhang/juejin-demo) · React, Fastify, PostgreSQL

A developer community with articles, short posts, courses, and a creator dashboard. The reader site and admin panel share a Fastify API, with Prisma migrations tracking changes to the PostgreSQL schema.

---

[掘金](https://juejin.cn/user/2999123452110574) · [X](https://x.com/zhaokunZhang2)
