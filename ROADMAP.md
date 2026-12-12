# YoungLionCast · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Establish provider ownership fixtures for first-party and native flows. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Close exchange cleanup gaps across interrupted confirmations. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Qualify simultaneous local destinations and independent disconnect recovery. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `64b45a289c`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 Account ownership — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Confirm a test channel and check only its owner sees metadata. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Try a second identity with matching display text and verify no ownership transfer. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 Callback state — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Follow a simulated exchange through pending and explicit confirmation. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Expire the session before callback and check state and credentials remain protected. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Desktop output — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Reopen a scene and compare source order and placement using a local receiver. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Disconnect a destination and verify preview remains usable without publishing. [Evidence criteria](ARCHITECTURE.md#L53-L55)
