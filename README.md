<div align="center">

# ⚰️ ExhumeAuth -- 

### Authentication, raised from the dead.
### OR WAIT. We'll show you that you ***CAN*** get an Is from an ***Auth***

*A small, dependency-light auth library for Node.js. The spiritual successor to HavenAuth — same ideas, fewer ghosts.*

[![npm](https://img.shields.io/badge/npm-v3.4.0-cb3837?logo=npm&logoColor=white)](#)
[![downloads](https://img.shields.io/badge/downloads-12k%2Fmo-brightgreen)](#)
[![build](https://img.shields.io/badge/build-passing-brightgreen)](#)
[![tests](https://img.shields.io/badge/séance-10%2F10-blueviolet)](#)
[![successor](https://img.shields.io/badge/successor%20to-HavenAuth-555)](#migrating-from-havenauth)
[![license](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

[Why](#why-exhumeauth) • [Install](#install) • [Quick Start](#quick-start) • [API](#api) • [Migrating from HavenAuth](#migrating-from-havenauth) • [Used By](#used-by)

</div>

---

## Overview

**ExhumeAuth** handles the unglamorous parts of authentication so you don't have to: hashing credentials, signing and verifying tokens, restoring sessions, and guarding routes. It's CommonJS, has a tiny surface, and leans on Node's built-in `crypto` — no sprawling dependency tree to audit.

The naming leans into a theme (you *exhume* a session, the *wardens* guard the gate), but the library underneath is deliberately plain: secrets come from config or the environment, never the source tree, and every primitive is built to fail closed.

## Why ExhumeAuth?

ExhumeAuth is the successor to **HavenAuth**. HavenAuth served well, but it carried a decade of compatibility cruft. ExhumeAuth keeps the parts people liked and buries the rest:

- 🪦 **Drop-in migration** — a HavenAuth compatibility shim ([`lib/havenauth-compat.js`](lib/havenauth-compat.js)) maps the old API onto the new core, so you can move incrementally.
- 🔐 **Secure by default** — PBKDF2 credential hashing, HMAC-signed tokens, fail-closed middleware.
- 🧩 **Tiny & explicit** — five primitives, zero magic globals, secrets only ever injected.
- 🧪 **Tested** — the `séance` suite ships green.

## Install

```bash
npm install exhumeauth
```

> Requires Node.js ≥ 18. No native build step.

## Quick Start

```js
const { exhume, wardens, embalm, sigils } = require('exhumeauth')

// 1. Raise the auth context once at boot.
const auth = exhume({
  secret: process.env.EXHUME_SECRET,   // never hardcode this
  ttl: '12h',
  roles: ['guest', 'member', 'admin'],
})

// 2. Store credentials safely.
const hash = await embalm.embalm('correct horse battery staple')
const ok   = await embalm.verify('correct horse battery staple', hash)

// 3. Issue and check tokens.
const token = sigils.sign({ sub: 'user-42', role: 'admin' }, auth)
const claims = sigils.verify(token, auth)   // throws if tampered/expired

// 4. Guard your routes (Express-style).
app.use('/admin', wardens.requireRole('admin'))
app.get('/me', wardens.requireToken, (req, res) => res.json(req.subject))
```

## API

| Export | Purpose |
|--------|---------|
| `exhume(options)` | Initialise the auth context (secret, ttl, roles, key store). |
| `embalm` | `embalm(password)` / `verify(password, hash)` — credential hashing. |
| `sigils` | `sign(claims, ctx)` / `verify(token, ctx)` — HMAC-signed tokens. |
| `grave` | Session store: `inter()`, `disinter()`, `entomb()`, `census()`. |
| `resurrect(token, ctx)` | Restore a session from a token, returning a result envelope. |
| `wardens` | Middleware: `requireToken`, `requireRole(role)`. |
| `ossuary` | Key/keyring abstraction (enforces minimum key length). |

Full signatures live in the source — each module is short and commented.

## Migrating from HavenAuth

The shim lets old code keep calling the HavenAuth names while you migrate:

```js
// Before (HavenAuth):
const haven = require('havenauth')
const hash = haven.hashPassword(pw)
const tok  = haven.createToken(user)

// After (no code change, via the compat shim):
const haven = require('exhumeauth/lib/havenauth-compat')
const hash = haven.hashPassword(pw)   // → embalm.embalm
const tok  = haven.createToken(user)  // → sigils.sign
```

Migrate module by module, then drop the shim when the last `havenauth` import is gone.

| HavenAuth | ExhumeAuth |
|-----------|-----------|
| `hashPassword` / `checkPassword` | `embalm.embalm` / `embalm.verify` |
| `createToken` / `validateToken` | `sigils.sign` / `sigils.verify` |
| `session` / `restoreSession` | `grave` / `resurrect` |

## Configuration

| Variable | Description |
|----------|-------------|
| `EXHUME_SECRET` | Signing secret for tokens (required; inject, don't commit). |
| `EXHUME_TTL` | Default token lifetime (optional; overrides `options.ttl`). |

## Used By

- 🍔 **[Digi-Diner Deluxe](https://github.com/dudewheresmyfood/Digi-Diner-Deluxe)** — diner ordering & ops platform (migrated from HavenAuth in v3).

> Using ExhumeAuth in production? Open a PR adding yourself here.

## Project Layout

```
ExhumeAuth/
├── src/
│   ├── index.js             # public API surface
│   ├── exhume.js            # init / config
│   ├── grave.js             # session store
│   ├── embalm.js            # credential hashing
│   ├── resurrect.js         # session restore
│   ├── sigils.js            # token sign / verify
│   ├── wardens.js           # route middleware
│   └── ossuary.js           # key store
├── lib/havenauth-compat.js  # migration shim
├── test/seance.test.js      # the séance suite
└── package.json
```

## Contributing

Issues and PRs welcome. Run `npm test` (the séance must stay green) and keep new modules small and single-purpose.

## License

[MIT](LICENSE) © **David Davis Davidson**

<div align="center"><sub>Some libraries die. This one came back.</sub></div>
