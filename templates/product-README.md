<h1 align="center">
  <img src="https://8auth.com/brand/marks/8auth-glyph-phosphor.svg" width="72" alt="8auth"><br>
  8auth / secrets
</h1>

<p align="center"><strong>Secrets, beside the app.</strong><br>
One small signed binary. No cluster. No remote command execution.</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-FFA630?style=flat-square" alt="MIT">
  <img src="https://img.shields.io/badge/status-pre--1.0-6A7076?style=flat-square" alt="pre-1.0">
  <img src="https://img.shields.io/badge/RSS%20gate-passing-6EE7A0?style=flat-square" alt="RSS gate">
</p>

---

```sh
curl -fsSL https://8auth.dev/install.sh | sh

8sm import .env --project payments --env production
8sm run --env production -- ./payments-api
```

## What this is

A secrets and parameter store that runs as a single node without consensus
infrastructure, injects values into your process, and produces a tamper-evident
event trail that never contains the values themselves.

- **`8sm`** — the CLI, and the primary interface
- **`8smd`** — the server daemon
- **`8sm-agent`** — optional local agent: cache plus Unix domain socket, zero resident executors

## What this will not do

| | |
|---|---|
| **No remote command execution** | There is no endpoint that runs code on your hosts. This is a refused capability, not a missing feature. |
| **No consensus infrastructure** | Single node, file storage. Start-to-ready is gated at 250 ms with 100K entries. |
| **No resident executor** | The agent holds zero executor processes while idle. CI never needs it. |
| **No secret values in the audit trail** | Events are queryable and tamper-evident against a retained external checkpoint. Tamper-*evident* — not tamper-proof. |

## Budgets, gated in CI

| Component and condition | Budget |
|---|---:|
| `8smd` anonymous RSS, idle, single node | ≤ 24 MiB |
| `8smd` RSS · 100 readers · 100K entries · 10 min | ≤ 64 MiB |
| `8sm-agent` RSS, idle, minimal build | ≤ 8 MiB |
| `8sm` stripped binary (x86_64-musl) | ≤ 8 MiB |
| Start-to-ready, warm cache, 1M entries | ≤ 1 s |

We gate on anonymous RSS, not PSS. Measurement rules, comparison conditions, and
the pinned OpenBao configuration are in [`benches/memory/`](benches/memory/).
If we meet neither comparison target we declare the memory thesis rejected and
publish the rejection here. We do not grant ourselves a waiver.

## Compatibility

Vault KV v2 client adapter · External Secrets Operator · published OpenAPI
document · `.env` / JSON / YAML / shell import and export · one-time, scheduled,
and read-through connectors.

## Status

Pre-1.0. The specification is public in [`SPEC.md`](SPEC.md); where a capability
is not yet implemented, the spec says so. Performance figures are engineering
budgets with published conditions, not category claims.

## License

MIT. No open-core tier, no BSL relicensing clause.
