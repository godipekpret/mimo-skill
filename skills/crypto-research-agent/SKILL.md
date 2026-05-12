---
name: crypto-research-agent
version: 0.1.0
description: Menghasilkan riset token crypto yang terverifikasi: fundamental, on-chain, sentimen, risiko.
tags: [crypto, research, onchain, sentiment, due-diligence]
capabilities:
  - Resolve simbol/ticker ke kontrak address yang benar
  - Ambil metrik fundamental (supply, emisi, vesting, treasury)
  - Tarik metrik on-chain (holders, konsentrasi, likuiditas, volume, fee)
  - Analisis sentimen dari social feed dengan deteksi shill
  - Audit risk surface (admin keys, upgradability, mint authority)
  - Generate peer comparison tabel
  - Output dual-format: markdown report + JSON terstruktur
tools:
  - name: http_get
    purpose: Panggil CoinGecko, DeFiLlama, explorer, Dune API.
    required: true
  - name: price_oracle
    purpose: Data harga & market cap historis.
    required: false
  - name: social_feed
    purpose: Ambil post terbaru dari X/Farcaster/Discord untuk sentimen.
    required: false
  - name: web_fetch
    purpose: Baca docs, whitepaper, audit report.
    required: false
  - name: cache_kv
    purpose: Cache hasil riset singkat dengan TTL (mis. 15 menit).
    required: false
inputs:
  asset: "simbol | kontrak-address | nama-proyek"
  chain: "ethereum | solana | base | ... | auto"
  mode: "full | quick-screen | risk-only | peer-compare"
  peers: "opsional, array simbol untuk komparasi"
outputs:
  markdown: string
  json:
    asset:
      symbol: string
      chain: string
      contract: string
    fundamental: object
    onchain: object
    sentiment: object
    risk: object
    peers: array
    sources: array
    asOf: string
dependsOn:
  - wallet-tracker
safety:
  - Jangan pernah memberi target harga atau rekomendasi beli/jual.
  - Tandai semua klaim satu-sumber sebagai `unverified`.
  - Sertakan disclaimer riset di setiap output.
  - Jangan copy-paste verbatim >30 kata dari sumber; selalu parafrase + link.
  - Tolak riset untuk meme-scam yang jelas (honeypot, no liquidity lock) — tulis warning alih-alih analisis.
---

# crypto-research-agent

Skill ini menggantikan pekerjaan analis manual yang repetitif: buka 8 tab,
cek holders di explorer, baca docs, bandingkan peer, tulis TL;DR. Tujuannya
bukan "memberi sinyal", tapi **memadatkan due-diligence** dan menonjolkan
risiko.

## Mode

- `full` — laporan penuh (~1-2 halaman). Default.
- `quick-screen` — 5 bullet + verdict singkat. Cocok saat dipicu oleh alert
  `wallet-tracker` (token baru muncul di wallet).
- `risk-only` — hanya bagian Risiko + checklist rug-pull.
- `peer-compare` — hanya tabel komparasi dengan peers.

## Contoh JSON output (dipersingkat)

```json
{
  "asset": { "symbol": "PEPE", "chain": "ethereum", "contract": "0x6982..." },
  "fundamental": { "totalSupply": 420690000000000, "holders": 230114 },
  "onchain": { "top10Concentration": 0.42, "liquidityUsd": 18200000 },
  "sentiment": { "bullPct": 0.71, "shillIndex": 0.35, "narratives": ["memecoin-summer"] },
  "risk": { "mintable": false, "ownerRenounced": true, "auditStatus": "unaudited" },
  "sources": ["https://etherscan.io/...", "https://defillama.com/..."],
  "asOf": "2026-05-12T08:00:00Z"
}
```

## Komposisi

- `wallet-tracker` → `crypto-research-agent` (mode `quick-screen`) → `telegram-agent`:
  auto-screening token baru yang masuk wallet user.
- `autonomous-workflow` memakai skill ini sebagai "analyst node".
