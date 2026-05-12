---
name: browser-automation
version: 0.1.0
description: Kontrol browser headless untuk scraping, form-filling, login, dan uji alur web end-to-end.
tags: [browser, automation, scraping, e2e, playwright]
capabilities:
  - Buka URL, navigasi multi-tab, tunggu selector/network idle
  - Ekstrak teks / atribut / screenshot dari DOM
  - Isi form, klik, upload file, scroll tak hingga
  - Handle login (cookies, localStorage, 2FA prompt via user)
  - Intercept request/response dan override header
  - Eksekusi JS arbitrer di page context
  - Rekam trace Playwright untuk debugging
tools:
  - name: browser_open
    purpose: Buka browser/context baru (Playwright/Puppeteer).
    required: true
  - name: browser_goto
    purpose: Navigasi ke URL dengan wait strategy.
    required: true
  - name: browser_query
    purpose: Query selector CSS/XPath, kembalikan text/attr/innerHTML.
    required: true
  - name: browser_click
    purpose: Klik elemen dengan retry.
    required: true
  - name: browser_type
    purpose: Ketik ke input, termasuk human-like delay.
    required: true
  - name: browser_screenshot
    purpose: Screenshot full page atau elemen.
    required: false
  - name: browser_eval
    purpose: Jalankan JS di page context.
    required: false
  - name: secret_store
    purpose: Ambil credential terenkripsi dari vault (tidak pernah plaintext di prompt).
    required: false
inputs:
  goal: "Deskripsi high-level, contoh: 'Login ke dashboard X dan ekspor CSV transaksi bulan ini'"
  startUrl: string
  credentialsRef: "handle ke secret_store, bukan plaintext"
  steps: "opsional: langkah eksplisit bila user memberi"
  output: "json | csv | screenshot | text"
outputs:
  status: "success | partial | failed"
  artifacts: array
  extractedData: object
  traceUrl: string
dependsOn: []
safety:
  - Jangan menyimpan password di memory atau log. Selalu via secret_store.
  - Hormati robots.txt dan ToS situs target. Tolak target yang jelas melanggar hukum (CSAM, phishing, dll).
  - Jangan bypass CAPTCHA komersial dengan farm manusia atau solver ilegal. Lempar ke user bila muncul.
  - Jangan auto-submit transaksi finansial tanpa konfirmasi manusia eksplisit.
  - Rate-limit request ke origin yang sama (default 1 req/detik) kecuali user override.
---

# browser-automation

Skill ini membungkus operasi browser headless jadi alat "tangan" untuk agent
lain. Dipakai ketika data hanya ada di balik login, JS-rendered, atau butuh
interaksi UI.

## Kapan dipakai

- Scrape dashboard yang tidak punya API publik.
- Submit form rutin (monitoring, reporting).
- End-to-end smoke test setelah deploy.
- Ambil screenshot bukti untuk arsip.

## Anti-pola

- Jangan pakai skill ini kalau ada API resmi — pakai `http_get` langsung.
- Jangan pakai untuk trading langsung — gunakan exchange API + konfirmasi
  manusia lewat `telegram-agent`.

## Contoh output

```json
{
  "status": "success",
  "artifacts": [
    { "type": "screenshot", "path": "/tmp/run-812/dashboard.png" },
    { "type": "csv", "path": "/tmp/run-812/tx-2026-05.csv", "rows": 214 }
  ],
  "extractedData": { "total": 214, "sumUsd": 18423.22 },
  "traceUrl": "file:///tmp/run-812/trace.zip"
}
```

## Komposisi

- `autonomous-workflow` → `browser-automation`: eksekusi langkah web dari plan.
- `browser-automation` → `telegram-agent`: kirim screenshot / status ke chat.
