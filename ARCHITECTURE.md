# YoungLionCast · architecture

Inspected [64b45a289c](https://github.com/YoungLionOrganization/YoungLionCast/commit/64b45a289c6c33d9ad0c37ddabac5240bd30d997) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

The account service links publishing identities. A desktop scene contains sources. Confirmed destinations select publishing channels for output. Preview does not grant publishing rights.

**Local references** — [CONTEXT.md](CONTEXT.md), [docs/architecture.md](docs/architecture.md).

**Verification entry point** — Use the Deno tests and native workflow with synthetic accounts and local stream receivers.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. Account ownership

[clients/account.ts](clients/account.ts) · [tests/auth_test.ts](tests/auth_test.ts)

Supabase identity and publishing authorization have separate lifetimes. Provider and stable ID determine ownership.

### 1.1 Baseline

Confirm a test channel and check only its owner sees metadata.

### 1.2 Boundary case

Try a second identity with matching display text and verify no ownership transfer.

## 2. Callback state

[supabase](supabase) · [tests/callback_cleanup_test.ts](tests/callback_cleanup_test.ts)

A browser proof and live originating session bind an exchange to the initiating account.

### 2.1 Baseline

Follow a simulated exchange through pending and explicit confirmation.

### 2.2 Boundary case

Expire the session before callback and check state and credentials remain protected.

## 3. Desktop output

[desktop/src/document.cpp](desktop/src/document.cpp) · [desktop/src/accounts.cpp](desktop/src/accounts.cpp)

A saved scene describes composition independently of destination credentials.

### 3.1 Baseline

Reopen a scene and compare source order and placement using a local receiver.

### 3.2 Boundary case

Disconnect a destination and verify preview remains usable without publishing.
