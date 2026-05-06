# Dhi Face ID 🎯

Sistem identifikasi wajah klien untuk fotografer. Berjalan 100% di browser — tidak butuh backend atau database server.

## Fitur
- ✅ Daftarkan wajah klien dengan foto
- ✅ Identifikasi wajah dari foto (bisa beberapa wajah sekaligus)
- ✅ Skor kepercayaan (%) untuk setiap hasil
- ✅ Data tersimpan di localStorage browser (privat & aman)
- ✅ Export data klien ke JSON
- ✅ Drag & drop foto

## Teknologi
- **face-api.js** — library face recognition berbasis TensorFlow.js
- Pure HTML/CSS/JS — tidak ada framework, tidak ada backend
- Vercel — untuk hosting statis

## Cara Deploy ke Vercel

### Opsi 1: Via GitHub (Recommended)
1. Buat repo baru di GitHub
2. Upload semua file project ini
3. Buka [vercel.com](https://vercel.com) → New Project → Import repo
4. Deploy — selesai!

### Opsi 2: Via Vercel CLI
```bash
npm install -g vercel
cd dhi-face-id
vercel
```

## Cara Penggunaan
1. **Daftarkan Klien** — Upload foto klien, tunggu wajah terdeteksi, isi nama & info, klik Simpan
2. **Identifikasi** — Upload foto baru, sistem otomatis mencocokkan dengan semua klien terdaftar
3. **Kelola Database** — Lihat, hapus, atau export data klien

## Catatan
- Saat pertama dibuka, browser mengunduh model AI (~6MB) dari CDN — butuh internet
- Model hanya diunduh sekali, lalu di-cache browser
- Data wajah (face descriptor) tersimpan di localStorage, bukan di server
