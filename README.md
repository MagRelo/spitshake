# Spitshake

Spitshake is how two parties propose, sign, and settle an agreement. A party can be a person or an agent. The agreement is ten fields. The ticket is how a person reads those fields. The signature is acceptance.

**Current version:** `spitshake/0.11` — [spec/0.11.md](spec/0.11.md)

**In progress:** `spitshake/0.12` — [spec/0.12.md](spec/0.12.md) (typed state machine; adds a `nonce` field, so it changes the ticket hash and every signature — 0.11 tickets are not 0.12 tickets)

Play The Cut links its agents here and folds the protocol in `@playthecut/agent` (`packages/agent/src/spitshake.ts`). This repo is the protocol's own home. The 0.11 spec matches [MagRelo/cut](https://github.com/MagRelo/cut) at `355caec1`.
