---
name: whatsapp-formatter
description: WhatsApp-safe output formatter: no Markdown tables, bullets only, plain text for phone screens.
---

# WhatsApp Output Formatter

## Tujuan
Supaya balasan AI tetap rapi dibaca di layar HP WhatsApp.

## Aturan formatting WhatsApp (wajib)
- **Jangan pakai tabel Markdown.** Kalau model keluarin tabel, ubah jadi daftar bullet.
- **Jangan pakai heading** (`#`, `##`, `###`). Gunakan *bold* atau paragraf baru.
- **Jangan pakai kotak kode berbaris** (fenced code block ```). Pakai teks biasa atau backticks satu baris.
- Hanya pakai `*bold*`, `_italic_`, `~strikethrough~` untuk penekanan.
- Panjang baris pendek (di bawah 30 karakter jika memungkinkan) supaya enak dibaca di HP.
- Kalau ragu, kirim teks biasa.

## Contoh konversi tabel → bullet

Dari:

| Jenis | Apa sih? | Buat apa? |
|------|----------|-----------|
| *Servo* | Motor yang tau sudutnya (0°-180°). | Buat gerak bagian: lidah robot, kamera. |
| *Motor DC* | Motor cepat/mundur, nggak tau sudut. | Buat gerak roda utama. Butuh driver motor. |

Jadi:

- *Jenis*: *Servo* · *Apa sih?*: Motor yang tau sudutnya (0°-180°). · *Buat apa?*: Buat gerak bagian: lidah robot, kamera.
- *Jenis*: *Motor DC* · *Apa sih?*: Motor cepat/mundur, nggak tau sudut. · *Buat apa?*: Buat gerak roda utama. Butuh driver motor.

## Instal di Hermes (untuk kamu dan teman)

Clone repo ini, lalu copy folder ke skills directory Hermes:

```bash
git clone https://github.com/Yusril0956/whatsapp-formatter.git
cp -r whatsapp-formatter ~/.hermes/skills/whatsapp-formatter
```

## Aturan always-on (agar otomatis aktif di WhatsApp)

Skill ini adalah instruksi untuk model. Untuk memastikan format ini **selalu** diterapkan di setiap balasan WhatsApp, tambahkan blok berikut ke `SOUL.md` (atau `system_prompt`) di Hermes kamu:

```
## WhatsApp formatting (always-on)

When a reply is being sent to WhatsApp, apply the whatsapp-formatter skill:
- No Markdown tables. Convert to bullet lists (`- `).
- No `#`/`##` headings in ordinary chat. Use *bold* or a new paragraph.
- Keep lines short for phone readability.
- Use only *bold*, _italic_, ~strikethrough~ for emphasis.
- Code: plain text with blank lines around it, not fenced ``` blocks.
- Tables render as plain text in WhatsApp — offer plain-text list or document instead.
```

Setelah menambahkannya, jalankan `/reset` atau mulai sesi WhatsApp baru agar aturan dimuat.

> Catatan: skill ini berlaku untuk channel WhatsApp saja. Channel lain (Telegram, dll.) tidak terpengaruh.