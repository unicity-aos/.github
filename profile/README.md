# Astrid

**A secure, auditable runtime for AI agents.**

Astrid is a user-space microkernel written in Rust. A small, dumb event router runs every agent capability as a sandboxed WebAssembly capsule behind a capability gate, and a tamper-evident audit chain records everything the system does.

The premise: an agent runtime is an operating-system problem, not a prompting problem. Authority should be a cryptographic capability, not a sentence in a system prompt. Every action should be sandboxed, gated, and auditable by construction. Astrid is that OS.

## The model

- **The kernel is dumb.** It routes IPC events, enforces capabilities, and owns the WebAssembly sandbox. It holds no business logic. All intelligence lives in capsules.
- **Capsules are WASM processes.** Each targets `wasm32-unknown-unknown`, declares its interface and the host resources it needs in a manifest, and reaches the rest of the system only over a typed IPC bus. No ambient authority, no raw syscalls.
- **Authority is a capability.** Permissions are ed25519-signed tokens, scoped per principal. A sub-agent can only ever be granted a narrower slice than its parent, never a wider one.
- **Everything is audited.** Host calls and IPC flow through a BLAKE3-linked audit chain, so the record of what an agent did is tamper-evident, not advisory.
- **Defense in depth, fail secure.** Input classification, capability validation, sandboxing, approval gates, and audit logging stack in front of every action. When a layer is unsure, it denies.

## Start here

- **[The Astrid Book](https://unicity-astrid.github.io/book/).** The canonical reference: the kernel, the capsule model, the host ABI, the bus, and the security model.
- **[The Contributor Handbook](https://unicity-astrid.github.io/handbook/).** How to work on Astrid: the polyrepo, the kernel-is-dumb law, the RFC process, and release standards.
- **[astrid](https://github.com/unicity-astrid/astrid).** The kernel: the daemon, the CLI, and the `astrid-*` crates.
- **[sdk-rust](https://github.com/unicity-astrid/sdk-rust).** The user-space SDK for building capsules.

## How it is organized

Astrid is a polyrepo. The kernel, the SDK, the design RFCs, and every capsule are separate repositories.

| Repository | What it is |
|------------|-----------|
| [`astrid`](https://github.com/unicity-astrid/astrid) | Kernel: daemon, CLI, sandbox, capability store, audit chain |
| [`sdk-rust`](https://github.com/unicity-astrid/sdk-rust) | Capsule SDK and host bindings |
| [`rfcs`](https://github.com/unicity-astrid/rfcs) | Proposals for any change to the kernel-to-user-space contract |
| `capsule-*` | Capsules: the agent capabilities themselves, each sandboxed and capability-scoped |

Frontends such as the CLI and web connect to a running kernel as uplinks over a Unix socket. One daemon, shared audit and capabilities across every connection.

---

Built by Unicity Labs. Dual-licensed under MIT and Apache 2.0.
