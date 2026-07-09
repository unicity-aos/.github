<p align="center">
  <a href="https://unicity-astrid.github.io/">
    <img src="../assets/astrid-github-preview.png" alt="Unicity Astrid OS" width="100%">
  </a>
</p>

# Unicity Astrid OS

**A modular operating system for AI agents. Build from sealed parts, swap them
later, and keep every capability under control.**

Unicity Astrid OS is a secure runtime for agents. A small, dumb kernel routes
events, enforces capabilities, runs the sandbox, and records the audit trail.
Everything an agent can do lives in a swappable WebAssembly capsule: the model,
the loop, memory, tools, skills, and frontends. The runtime does not ask you to
trust the prompt; it gives the agent only the authority you grant.

## Quick start

```bash
brew tap unicity-astrid/tap && brew install astrid
astrid init      # choose a provider and install a capsule bundle
astrid doctor    # verify the runtime, capsules, and LLM
astrid chat      # start an agent session
```

Install Unicity Astrid OS from [GitHub Releases](https://github.com/unicity-astrid/astrid/releases),
Homebrew, or source. The [Unicity Astrid OS website](https://unicity-astrid.github.io/)
runs a real kernel in the browser and is the best first tour of the system.

## The model

- **One small, dumb kernel.** It routes IPC, enforces capabilities, runs the
  sandbox, and holds no agent logic or tool schemas.
- **Everything else is a capsule.** Capsules are sealed WebAssembly processes
  with an explicit manifest. Replace a model, tool, memory, or frontend without
  forking the operating system.
- **Power only narrows.** Capabilities are signed, principal-scoped tokens, not
  prompt instructions. A helper can receive less authority than its caller,
  never more.
- **Every sensitive action is accountable.** Capability decisions and host
  effects land in a signed, hash-linked audit chain.

## Start here

| Start with | Use it for |
| --- | --- |
| [Unicity Astrid OS](https://github.com/unicity-astrid/astrid) | Install and run the kernel, daemon, CLI, sandbox, capability store, and audit chain. |
| [The Unicity Astrid OS Book](https://unicity-astrid.github.io/book/) | Understand the kernel, capsules, host ABI, event bus, and security model. |
| [The Contributor Handbook](https://unicity-astrid.github.io/handbook/) | Navigate the polyrepo, contribution workflow, RFC process, and release standards. |
| [sdk-rust](https://github.com/unicity-astrid/sdk-rust) | Build Rust capsules. |
| [sdk-js](https://github.com/unicity-astrid/sdk-js) | Build JavaScript and TypeScript capsules. |

## How the repositories fit together

Astrid is a polyrepo. The privileged runtime, author SDKs, public contracts, and
reference capsules are separate repositories so each boundary is explicit.

| Repository | Role |
| --- | --- |
| [`astrid`](https://github.com/unicity-astrid/astrid) | The Unicity Astrid OS kernel: daemon, CLI, WebAssembly sandbox, capability enforcement, and audit. |
| [`sdk-rust`](https://github.com/unicity-astrid/sdk-rust) | Rust SDK and bindings for capsule authors. |
| [`sdk-js`](https://github.com/unicity-astrid/sdk-js) | JavaScript and TypeScript SDK for capsule authors. |
| [`wit`](https://github.com/unicity-astrid/wit) | Canonical typed contracts between the kernel and capsules. |
| [`rfcs`](https://github.com/unicity-astrid/rfcs) | Proposals for changes to public contracts and the host ABI. |
| [`capsule-*`](https://github.com/orgs/unicity-astrid/repositories?q=capsule-&type=all&language=&sort=name) | Reference capsules for files, HTTP, shell access, memory, sessions, providers, and more. |
| [`oracles`](https://github.com/unicity-astrid/oracles) | Governed host adapters for Claude Code, Grok Build, and Codex. |
| [`astralis`](https://github.com/unicity-astrid/astralis) | The flagship Unicity distribution: a curated Astrid capsule bundle. |

## Build with Unicity

Astrid is an open-source Unicity project, dual-licensed under MIT and Apache
2.0. Browse [awesome-astrid](https://github.com/unicity-astrid/awesome-astrid)
for projects built on the runtime, or start by writing a focused capsule for a
single capability.
