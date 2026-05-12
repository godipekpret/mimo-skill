---
name: wallet-tracker
version: 0.1.0
description: Pantau saldo, transaksi, dan PnL wallet on-chain lintas chain (EVM & Solana).
tags: [crypto, onchain, monitoring, evm, solana]
capabilities:
  - Resolve alamat wallet dari ENS/SNS/handle
  - Ambil saldo native + ERC20/SPL token
  - Ambil riwayat transaksi dengan filter waktu & kontrak
  - Hitung approx PnL realized/unrealized memakai harga referensi
  - Deteksi event penting (large transfer, approval risk, rug risk)
  - Emit notifikasi terstruktur yang siap dikonsumsi skill lain
tools:
  - name: http_get
    purpose: Panggil RPC JSON & explorer API (Etherscan, Solscan, Helius, dll).
    required: true
  - name: http_post
    purpose: Panggil RPC JSON-RPC batch.
    required: false
  - name: price_oracle
    purpose: Ambil harga spot untuk valuasi (CoinGecko / Pyth / DeFiLlama).
    required: false
  - name: cache_kv
    purpose: Cache respons RPC agar hemat rate-limit.
    required: false
inputs:
  address: "0x... | <solana-pubkey> | <ens-name>"
  chains: ["ethereum", "base", "arbitrum", "solana"]
  window: "24h | 7d | 30d | all"
  include: ["balances", "transfers", "pnl", "risk"]
outputs:
  summary:
    totalValueUsd: number
    chains: object
  balances: array
  transfers: array
  pnl:
    realizedUsd: number
    unrealizedUsd: number
  alerts: array
dependsOn: []
safety:
  - Jangan pernah meminta atau menyimpan private key / seed phrase.
  - Jangan menandatangani atau broadcast transaksi.
  - Tandai data PnL sebagai perkiraan, bukan akunting pajak.
  - Redact alamat di log jika user meminta privacy mode.
---

# wallet-tracker

Skill read-only untuk observasi wallet. Dipakai sendiri sebagai monitor, atau
sebagai sumber data untuk `crypto-research-agent` dan `telegram-agent`
(notifikasi).

## Kapan dipakai

- "Lacak wallet X, kabari kalau ada transfer > $10k."
- "Hitung PnL 30 hari wallet vitalik.eth di Base."
- "Ada approval berbahaya di wallet saya?"

## Kontrak input

Lihat frontmatter `inputs`. Default: semua chain populer, window `24h`,
include `["balances","transfers"]`.

## Contoh output (dipersingkat)

```json
{
  "summary": { "totalValueUsd": 12843.51, "chains": { "ethereum": 9320.1, "base": 3523.41 } },
  "balances": [
    { "chain": "ethereum", "symbol": "ETH", "amount": 2.41, "valueUsd": 7820.0 }
  ],
  "transfers": [
    { "hash": "0x...", "ts": 1731024000, "direction": "out", "symbol": "USDC", "amount": 500 }
  ],
  "alerts": [
    { "type": "large_transfer", "severity": "info", "amount": 500, "symbol": "USDC" }
  ]
}
```

## Komposisi

- `wallet-tracker` → `telegram-agent`: push alert ke chat.
- `wallet-tracker` → `crypto-research-agent`: minta konteks token yang muncul
  di `balances` tapi belum dikenal.
