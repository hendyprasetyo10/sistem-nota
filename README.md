# Panduan pasang Sistem Nota (website + data online)

Hasil akhir: website `https://USERNAME.github.io/sistem-nota/`, login dengan Google, data sama di semua perangkat, tetap bisa dipakai saat offline.

## Bagian A — Firebase (database online gratis dari Google)
1. Buka https://console.firebase.google.com, login akun Google → **Create a project / Buat proyek** → nama `sistem-nota` → Google Analytics boleh dimatikan → **Create project**.
2. Menu kiri **Build → Authentication** → **Get started** → tab **Sign-in method** → pilih **Google** → aktifkan (**Enable**) → pilih email dukungan → **Save**.
3. Menu kiri **Build → Firestore Database** → **Create database** → lokasi **asia-southeast2 (Jakarta)** → mode **production** → **Create**.
4. Di Firestore buka tab **Rules** → hapus isinya → tempel isi file `firestore.rules` → ganti `EMAIL_ANDA@gmail.com` dengan email Google Anda (karyawan: tambahkan email lain dipisah koma) → **Publish**.
5. Klik ikon gerigi ⚙ → **Project settings** → bagian **Your apps** → klik ikon **</>** (Web) → nama `nota` → **Register app**. Akan muncul `firebaseConfig = { apiKey: ..., ... }`.
   Buka file `firebase-config.js` dengan Notepad, ganti tiap nilai `ISI_...` dengan nilai dari Firebase (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId). Simpan.

## Bagian B — GitHub Pages (alamat website)
6. Login https://github.com → **+ → New repository** → nama `sistem-nota` → **Public** → **Create repository**.
7. Klik **uploading an existing file** → seret SEMUA file dari folder ini (termasuk `firebase-config.js` yang sudah diisi) → **Commit changes**.
8. **Settings → Pages** → Source **Deploy from a branch** → Branch **main**, folder **/ (root)** → **Save**. Tunggu 1–3 menit, alamat website muncul di halaman itu.

## Bagian C — Sambungkan & pindahkan data
9. Kembali ke Firebase → **Authentication → Settings → Authorized domains** → **Add domain** → isi `USERNAME.github.io` (tanpa https dan tanpa /sistem-nota) → **Add**.
10. Buka alamat website → **Masuk dengan Google**. Kanan atas berubah jadi “Tersimpan online”.
11. Pindahkan data lama: di versi Claude buka **Data toko → Unduh backup**. Di website: **Data toko → Pulihkan dari file backup** → **Pulihkan data**. Data otomatis naik ke online.
12. Di HP/komputer lain: buka alamat yang sama → Masuk dengan Google → data langsung muncul. Klik **Pasang aplikasi** supaya ada ikon di layar.

## Catatan
- Isi `firebase-config.js` memang boleh publik; yang menjaga data adalah aturan di langkah 4 (hanya email terdaftar).
- Akun yang tidak terdaftar akan melihat pesan “belum diberi akses”.
- Tombol email di kanan atas = **Keluar** (klik dua kali). Saat keluar, salinan data di perangkat itu dihapus; data online tetap aman.
- Memperbarui aplikasi: unggah `index.html` baru, lalu di `sw.js` naikkan `VERSI` (mis. `nota-v2` → `nota-v3`).
- Tetap unduh backup sesekali sebagai cadangan.
