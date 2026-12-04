# Deepening Shallow Modules

How to merge and deepen a cluster of shallow modules safely, given its dependencies. Uses the vocabulary in [SKILL.md](SKILL.md): **module**, **interface**, **seam**, **adapter**.

## Dependency categories

Classify a candidate's dependencies first. The category determines how the deepened module is tested across its seam.

### 1. In-process

Pure computation, in-memory state, no I/O. Always deepenable: merge the modules and test through the new interface directly. No adapter needed.

### 2. Local-substitutable

Dependencies with local test stand-ins (e.g. embedded DB, in-memory filesystem). Deepenable when a stand-in exists. Test the deepened module against the stand-in; keep the seam internal with no extra port on the external interface.

### 3. Remote but owned (Ports & Adapters)

Your own services across a network boundary (microservices, internal APIs). Define a **port** (interface) at the seam. The deep module owns the logic; transport is injected as an **adapter** (HTTP/gRPC/queue in production, in-memory fake in tests).

### 4. True external (Mock)

Third-party services you do not control (payment gateways, email providers, etc.). Accept the dependency as an injected port and supply a mock adapter in tests.

## Seam discipline

- **One adapter means a hypothetical seam; two adapters mean a real one.** Do not add a port unless at least two adapters are justified (typically production + test). A single-adapter seam is pure indirection.
- **Internal seams vs external seams.** A deep module can have internal seams inside its implementation; do not expose them through the external interface just for tests.

## Testing strategy: replace, don't layer

- Delete obsolete unit tests on old shallow modules once tests at the deepened module's interface cover the behaviour.
- Write new tests at the deepened module's interface — the **interface is the test surface**.
- Assert on observable outcomes through the interface, never internal state, so tests survive internal refactors.
