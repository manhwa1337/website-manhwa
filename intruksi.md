# Intruksi: Membuat Halaman Brand Baru

## Pemicu
Kalau user bilang **"baca intruksi"** / **"ikuti intruksi"** / sejenisnya, baca file ini lalu **langsung jalankan** proses di bawah.

- Jika nama brand belum disebut → **tanya dulu**: *"Nama brand-nya apa?"*
- Setelah dapat nama brand → langsung buat/edit file tanpa banyak tanya.

## Tujuan
Membuat file `<BRAND>.html` baru dari template, dengan:
1. Semua teks brand lama diganti ke brand baru.
2. Title & description diperbarui sesuai aturan.
3. **URL/href TIDAK diubah** — murni teks saja.

## Template
- File acuan: `index.html`.
- Copy template → `<BRAND>.html` (nama brand uppercase, contoh: `LUNATOTO.html`).

## Langkah Kerja

### 1. Ganti semua teks brand lama → brand baru
- Brand lama default: `DEWATOTO` (uppercase).
- Ganti **SEMUA** kemunculan `DEWATOTO` menjadi `<BRAND>`.
- Cakupan teks: `keywords`, label nav (`LOGIN`, `LINK`, `SITUS`, `APK`, `SLOT`, `AGEN`, `ALTERNATIF`, `GACOR`), JSON-LD (`name`, `sku`, `organization`, `publisher`, `sameAs`), `alt` gambar, nama warna/produk, judul FAQ, isi FAQ, review, dan teks lain.
- Case-sensitive: `DEWATOTO` → `<BRAND>`.
- Target: **0 sisa** `DEWATOTO`.

### 2. JANGAN ubah URL
- Semua `href`, `src`, `content` berisi URL, `canonical`, `alternate`, redirect CTA, social links (`facebook.com/...`, `youtube.com/...`, `telegram/...`), dan path domain **dibiarkan apa adanya**.
- Walaupun URL mengandung nama brand lama, **jangan diganti**. Hanya teks yang diubah.

### 3. Update title & description
Aturan:
- Bahasa **Indonesia**, rapi, SEO-friendly, niche sama (arena game online).
- **Title**: **70–75 karakter**, mengandung nama brand, format `BRAND - ...`.
- **Description**: **130–135 karakter**, mengandung nama brand, natural.
- **Wording WAJIB BEDA tiap brand** (fresh, hindari duplikat / copyright).
- Sinkronkan ke semua mirror:
  - `<title>`
  - `<meta name="description">`
  - `<meta property="og:title">`
  - `<meta property="og:description">`
  - JSON-LD `name` dan `description`
  - `<h1>` dan `<h2>`
  - paragraf intro
  - `design__design_title` di `dataLayer`

### 4. Verifikasi
- `grep -c 'DEWATOTO' <BRAND>.html` → harus **0**.
- Panjang title **70–75**, description **130–135**.
- Title & description **unik** (beda dari brand lain).
- JSON-LD tetap valid.
- URL tidak berubah.

## Contoh Hasil (sudah dibuat)

| File | Title (len) | Description (len) |
|---|---|---|
| `LUNATOTO.html` | LUNATOTO - Arena Game Online Seru dengan Nuansa Petualangan Tanpa Batas (71) | LUNATOTO tempat main game online bernuansa petualangan seru dengan transaksi kilat, layanan sigap, dan promo menarik yang mudah diraih. (135) |
| `DEWI111.html` | DEWI111 - Arena Game Online Ringan dan Cepat dengan Akses Tanpa Hambatan (72) | DEWI111 situs game online yang aman dan nyaman dengan akses ringan tanpa hambatan, transaksi cepat, serta promo yang mudah diraih. (130) |
| `BABATOTO.html` | BABATOTO - Arena Game Online Seru dengan Layanan Sigap dan Akses Mudah (70) | BABATOTO arena game online seru dengan layanan sigap, proses transaksi kilat, dan promo menarik yang juga gampang diraih kapan pun. (131) |
| `EMPIRE888.html` | EMPIRE888 - Arena Game Online Premium dengan Akses Cepat Tanpa Hambatan (71) | EMPIRE888 tempat main game online premium yang aman, akses cepat tanpa hambatan, layanan sigap, dan promo mudah diraih setiap hari. (131) |

## Catatan Penting
- Jangan ubah URL meski mengandung nama brand lama.
- Jangan sentuh struktur, desain, atau script selain teks brand + title/desc.
- Fokus: **teks brand** + **title** + **description** saja.
