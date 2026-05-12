---
name: autonomous-workflow
version: 0.1.0
description: Orchestrator goal-driven yang merencanakan, merantai, dan memantau skill lain hingga goal tercapai.
tags: [orchestrator, planner, agentic, workflow]
capabilities:
  - Parse goal bahasa alami jadi DAG langkah
  - Pilih skill yang tepat berdasar kapabilitas di registry
  - Eksekusi langkah sekuensial/paralel dengan budget waktu & biaya
  - Retry, fallback, dan self-repair plan bila langkah gagal
  - Checkpoint state ke penyimpanan agar bisa resume
  - Human-in-the-loop gate lewat `telegram-agent`
  - Trace eksekusi lengkap untuk audit
tools:
  - name: skill_registry
    purpose: List & load SKILL.md dari folder skills/.
    required: true
  - name: skill_invoke
    purpose: Eksekusi skill lain dengan payload sesuai kontrak inputs.
    required: true
  - name: cache_kv
    purpose: Simpan checkpoint state & memo hasil langkah.
    required: true
  - name: clock
    purpose: Sumber waktu untuk scheduling & TTL.
    required: false
  - name: tracer
    purpose: Kirim span/trace ke OpenTelemetry collector.
    required: false
inputs:
  goal: "Deskripsi outcome dalam bahasa alami"
  constraints:
    budgetMs: number
    budgetUsd: number
    maxSteps: number
  schedule: "once | cron-expression"
  hitl:
    enabled: boolean
    channel: "telegram | none"
  context: "opsional: data awal yang relevan"
outputs:
  status: "success | partial | failed | awaiting-hitl"
  plan: array
  steps: array
  result: object
  traceId: string
dependsOn:
  - wallet-tracker
  - browser-automation
  - telegram-agent
  - crypto-research-agent
safety:
  - Jangan eksekusi aksi destruktif tanpa HITL confirm bila `hitl.enabled=true`.
  - Enforce `budgetMs` & `budgetUsd`. Stop dan laporkan partial bila tercapai.
  - Sanitasi input yang mengalir antar skill; jangan propagasi raw credential.
  - Log trace tanpa PII/secret (redact otomatis).
  - Deteksi loop: jika plan merevisi dirinya >N kali tanpa progress, stop dan minta user.
---

# autonomous-workflow

Skill ini adalah **otak** dari sistem. Skill lain adalah otot. Kamu memberi
goal, orchestrator menyusun plan, memilih skill, menjalankan, dan membereskan
kegagalan. Pola yang didorong industri (termasuk Xiaomi HyperAI yang menggeser
asisten ke agent yang menyelesaikan goal multi-step) dibungkus di sini.

## Kapan dipakai

- Goal multi-step yang butuh beberapa skill (mis. "setiap jam 8 pagi, cek
  wallet saya, kalau ada token baru masuk riset cepat dan kabari saya").
- Operasi yang butuh scheduling + HITL gate.
- Pipeline yang butuh retry & fallback cerdas.

## Model eksekusi

1. **Plan**: goal → DAG langkah `{ skill, args, dependsOn }`.
2. **Dispatch**: eksekusi node yang dependency-nya beres, paralel bila bisa.
3. **Observe**: tiap node emit event `started/succeeded/failed/timeout`.
4. **Repair**: on failure → pilih strategi (retry / alternatif skill /
   minta HITL / abort).
5. **Settle**: gabungkan hasil → output sesuai kontrak.

## Contoh plan (JSON)

```json
{
  "goal": "Auto-screen token baru di wallet saya",
  "plan": [
    { "id": "n1", "skill": "wallet-tracker", "args": { "address": "0x...", "window": "1h", "include": ["balances"] } },
    { "id": "n2", "skill": "crypto-research-agent", "args": { "asset": "{{ n1.balances[?new].symbol }}", "mode": "quick-screen" }, "dependsOn": ["n1"] },
    { "id": "n3", "skill": "telegram-agent", "args": { "mode": "send", "chatId": "@me", "text": "{{ n2.markdown }}" }, "dependsOn": ["n2"] }
  ]
}
```

## HITL gate

Saat plan mencapai langkah bertanda `requiresConfirm`, orchestrator pause dan
kirim kartu konfirmasi lewat `telegram-agent`. Ada tiga hasil: `confirm`,
`cancel`, `timeout` (default 5 menit → treated as cancel).

## Observability

- Setiap step punya `spanId` + `traceId`.
- Artefak disimpan di content-addressable store, direferensi via URI, bukan
  inline.

## Komposisi skill dalam repo ini

```
autonomous-workflow
├── wallet-tracker          (sensor on-chain)
├── crypto-research-agent   (analyst)
├── browser-automation      (tangan untuk UI web)
└── telegram-agent          (mulut & telinga ke user)
```
