<div align="center">

# Flamebaze

**Open-source, self-hosted Firebase alternative engineered in Rust.**

[![GitHub Org](https://img.shields.io/badge/GitHub-flamebaze-181717?style=flat-square&logo=github)](https://github.com/flamebaze)
[![Built With Rust](https://img.shields.io/badge/Built_With-Rust-DEA584?style=flat-square&logo=rust&logoColor=black)](https://www.rust-lang.org/)
[![License](https://img.shields.io/badge/License-Apache_2.0_%2F_MIT-blue?style=flat-square)](https://github.com/flamebaze/flamebaze)

</div>

---

### What is Flamebaze?

**Flamebaze** provides a high-performance, self-hosted Backend-as-a-Service (BaaS) stack with zero vendor lock-in. Built from the ground up in **Rust**, it delivers memory-safe, low-latency primitives for modern web and mobile applications—deployable as a single binary or via Docker Compose.

### Core Modules

| Module | Description |
| :--- | :--- |
| **Authentication** | JWT-based user auth, session management, role-based access control, and OAuth provider hooks. |
| **Document Database** | Real-time, schema-flexible document store with structured querying and security rules. |
| **Object Storage** | S3-compatible file and media storage with signed URLs and access policies. |
| **Edge / Serverless Functions** | Isolated runtime hooks for event-driven backend logic and webhooks. |
| **Client SDKs** | Type-safe JavaScript/TypeScript SDK designed for drop-in integration with React, Next.js, and Node.js. |

---

### Repositories

- **[`flamebaze/flamebaze`](https://github.com/flamebaze/flamebaze)** — Core Rust server engine, CLI, and Docker deployment manifests.
- **[`flamebaze/flamebaze-js-sdk`](https://github.com/flamebaze/flamebaze-js-sdk)** — Official JavaScript / TypeScript client SDK.

---

### Quick Start

```bash
git clone [https://github.com/flamebaze/flamebaze.git](https://github.com/flamebaze/flamebaze.git)
cd flamebaze
docker compose up -d

```

---

### Contributing & Community

Contributions, bug reports, and architecture discussions are welcome across all repositories:

1. Check open issues tagged `good first issue` or `help wanted` in [`flamebaze/flamebaze`](https://www.google.com/search?q=https://github.com/flamebaze/flamebaze/issues).
2. Fork the repository and open a Pull Request against `main`.
3. Follow standard `cargo fmt` and `cargo clippy` checks before submitting.