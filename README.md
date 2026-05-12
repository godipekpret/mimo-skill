# mimo-skill

Kumpulan **reusable agent skills** yang bisa di-plug ke agent runtime mana pun
(Kiro, Claude Skills, OpenAI Assistants, LangChain, CrewAI, custom MCP server,
dll). Didesain mengikuti arah industri ke **agentic workflow** — termasuk
dorongan Xiaomi lewat HyperOS / HyperAI yang menggeser asisten dari reaktif ke
agen yang bisa menyelesaikan goal multi-step secara otonom.

## Filosofi

1. **Skill = kontrak, bukan kode.** Setiap skill hanya mendeskripsikan
   kapabilitas, kontrak input/output, tools yang dibutuhkan, dan contoh
   invocation. Implementasi tool-nya tetap bebas (Python, TS, MCP, dst).
2. **Composable.** Skill-skill di bawah `skills/` dirancang untuk bisa dirantai
   oleh `autonomous-workflow` sebagai orchestrator.
3. **Portable.** Format `SKILL.md` + frontmatter YAML bisa dibaca runtime apa
   pun. Tidak ada dependency runtime yang di-lock.

## Skill yang tersedia

| Skill | Ringkasan |
|---|---|
| [`wallet-tracker`](./skills/wallet-tracker) | Pantau saldo, transaksi, & PnL wallet on-chain (EVM/Solana) real-time. |
| [`browser-automation`](./skills/browser-automation) | Kontrol browser headless untuk scraping, form-filling, dan uji alur web. |
| [`telegram-agent`](./skills/telegram-agent) | Kirim/terima pesan Telegram, handle command bot, notifikasi event. |
| [`crypto-research-agent`](./skills/crypto-research-agent) | Riset token: fundamental, on-chain metrics, sentimen, narasi. |
| [`autonomous-workflow`](./skills/autonomous-workflow) | Orchestrator yang merantai skill lain jadi goal-driven pipeline. |

## Struktur skill

Setiap skill berada di `skills/<nama-skill>/` dengan minimum:

```
skills/<nama-skill>/
├── SKILL.md       # Manifest: metadata, tools, I/O contract
└── prompt.md      # System prompt siap-pakai untuk agent runtime
```

Schema manifest ada di [`schema/skill.schema.json`](./schema/skill.schema.json).

## Cara memakai

### 1. Sebagai prompt/steering (paling sederhana)

Copy isi `skills/<nama-skill>/prompt.md` ke system prompt agent kamu. Selesai.

### 2. Sebagai skill pack Claude / Kiro

Letakkan folder skill di `~/.claude/skills/` atau `.kiro/steering/`. Runtime
akan membaca frontmatter `SKILL.md` untuk auto-discovery.

### 3. Sebagai node di orchestrator

Pakai `autonomous-workflow` sebagai planner, dan skill lain sebagai
executor-nya. Lihat `skills/autonomous-workflow/prompt.md`.

## Roadmap

- [ ] Tambah skill: `defi-yield-scanner`, `nft-floor-watcher`, `email-agent`
- [ ] Adapter MCP untuk tiap skill
- [ ] Evaluasi/benchmark per skill
