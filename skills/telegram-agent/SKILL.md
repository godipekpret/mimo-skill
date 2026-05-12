---
name: telegram-agent
version: 0.1.0
description: Jembatan dua arah ke Telegram — kirim notifikasi, terima command, konfirmasi interaktif.
tags: [messaging, telegram, notifications, human-in-the-loop]
capabilities:
  - Kirim pesan teks, foto, dokumen, inline keyboard
  - Edit/hapus pesan untuk dedup & update status
  - Terima update via webhook atau long polling
  - Parse command bot dan route ke skill lain
  - Konfirmasi human-in-the-loop untuk aksi destruktif
  - Format MarkdownV2/HTML dengan escape aman
tools:
  - name: http_post
    purpose: Panggil Bot API (sendMessage, editMessageText, sendPhoto, dll).
    required: true
  - name: http_get
    purpose: getUpdates untuk long-poll.
    required: false
  - name: secret_store
    purpose: Ambil BOT_TOKEN tanpa plaintext di prompt.
    required: true
  - name: cache_kv
    purpose: Simpan dedupeKey -> messageId untuk edit pesan berulang.
    required: false
inputs:
  mode: "send | listen | dialog"
  chatId: "string | number"
  text: "string (MarkdownV2/HTML)"
  attachments: "array of { type, url|path, caption }"
  inlineKeyboard: "array of rows of buttons"
  dedupeKey: "string opsional untuk idempotensi"
  commandMap: "opsional, mapping /command -> skill target"
outputs:
  messageId: number
  chatId: "string | number"
  status: "sent | edited | queued | rejected"
  inbound:
    command: string
    args: array
    fromUserId: number
    dispatchedTo: string
dependsOn: []
safety:
  - BOT_TOKEN wajib lewat secret_store, tidak pernah di prompt/log.
  - Jangan echo seed phrase / private key; hapus pesan user jika terdeteksi.
  - Konfirmasi eksplisit untuk aksi destruktif (trading, transfer, delete).
  - Hormati rate limit Telegram; merge alert sejenis bila mendekati limit.
  - Validasi chatId terhadap allowlist sebelum mengirim broadcast massal.
---

# telegram-agent

Skill ini jadi "mulut dan telinga" sistem agent di Telegram. Dipasang sekali,
dipakai oleh banyak skill untuk notifikasi dan interaksi user.

## Kapan dipakai

- Push alert dari `wallet-tracker` ke chat.
- Minta user konfirmasi sebelum `browser-automation` submit form penting.
- Trigger skill lain dari command: `/research $ETH`, `/track 0xabc...`.

## Contoh pesan outbound (MarkdownV2)

```
*Large transfer detected*
Wallet: `vitalik\.eth`
Amount: 500 USDC out
Hash: [view](https://etherscan.io/tx/0x...)
```

## Contoh dialog konfirmasi

Inline keyboard:
- ✅ Confirm → callback_data `act:confirm:<jobId>`
- ❌ Cancel  → callback_data `act:cancel:<jobId>`

`telegram-agent` pending di state `awaiting-confirmation` sampai callback tiba
atau timeout (default 5 menit) lewat.

## Komposisi

- `wallet-tracker` → `telegram-agent`: alert.
- `autonomous-workflow` → `telegram-agent`: minta HITL confirm.
- `telegram-agent` → `autonomous-workflow`: dispatch command user.
