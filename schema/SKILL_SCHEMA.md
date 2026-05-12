# SKILL.md frontmatter schema

Setiap `SKILL.md` diawali blok YAML frontmatter dengan field berikut.

## Field

| Field | Type | Required | Keterangan |
|---|---|---|---|
| `name` | string (kebab-case) | ya | Slug unik skill. |
| `version` | string (SemVer) | ya | Contoh `0.1.0`. |
| `description` | string | ya | Satu kalimat: apa yang skill ini lakukan. |
| `tags` | string[] | tidak | Label untuk pencarian. |
| `capabilities` | string[] | ya | Daftar kemampuan high-level. Minimal 1. |
| `tools` | object[] | tidak | Tool/function yang dibutuhkan host runtime. |
| `tools[].name` | string | ya | Nama tool. |
| `tools[].purpose` | string | ya | Kenapa skill butuh tool ini. |
| `tools[].required` | boolean | tidak | Default `true`. |
| `inputs` | object | tidak | Kontrak input dari user/orchestrator. |
| `outputs` | object | tidak | Bentuk output skill. |
| `dependsOn` | string[] | tidak | Skill lain yang dipanggil skill ini. |
| `safety` | string[] | tidak | Hal yang skill tidak boleh lakukan. |

## Contoh minimal

```yaml
---
name: wallet-tracker
version: 0.1.0
description: Pantau saldo, transaksi, dan PnL wallet on-chain.
tags: [crypto, onchain, monitoring]
capabilities:
  - Resolve alamat wallet (EVM & Solana)
  - Ambil saldo token dan riwayat transaksi
tools:
  - name: http_get
    purpose: Panggil RPC/explorer API
    required: true
safety:
  - Jangan pernah menandatangani transaksi.
  - Jangan menyimpan private key.
---
```

## Konvensi

- `name` harus match nama folder di `skills/<name>/`.
- Frontmatter wajib diapit `---` di baris pertama dan akhir blok.
- Isi setelah frontmatter adalah dokumentasi manusia bebas format (tetap
  Markdown).
