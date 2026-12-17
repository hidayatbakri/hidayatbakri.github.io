# Handoff FE: T-ADD-UMFI-CLOUD-SHOWCASE - Tambah Showcase UMFI Cloud, Penyeragaman Ikon Kontak X, & Penyesuaian Leading Hero

## Apa yang berubah
- Menambahkan aset gambar proyek baru `assets/umficloud.jpg` (147.007 bytes).
- Menyesuaikan `leading-tight` menjadi `leading-[1.15]` pada hero headline `<h2 data-i18n="hero.headline">` di `index.html` (`L155`) agar jarak antar baris font display Anton lebih rapat namun tetap lega.
- Menambahkan kartu proyek **Project 1: UMFI Cloud — Sharia ERP & Accounting SaaS** di `#projects` (`index.html` `L733-L802`) lengkap dengan gambar `./assets/umficloud.jpg`, tag teknologi (`Go`, `Vue 3`, `TypeScript`, `PostgreSQL`, `Redis`), deskripsi `data-i18n="projects.umfi.desc"`, serta tautan eksternal `https://umfic.id` (`target="_blank" rel="noopener noreferrer"`), dan menomori ulang komentar `Project 2: MyPMB` hingga `Project 6: Applied Vision` (`L802`, `L871`, `L935`, `L999`, `L1062`).
- Menyeragamkan ikon pada kanal kontak **X (Twitter)** di `#contact` (`index.html` `L1226`) dari `bi-twitter-x text-2xl` menjadi `bi-arrow-right text-3xl` agar konsisten dengan Email, LinkedIn, dan GitHub.
- Menambahkan kunci terjemahan `"projects.umfi.desc"` pada `translations.en` (`index.html` `L1327`) dan `translations.id` (`index.html` `L1411`).
- Mengompilasi ulang Tailwind CSS ke `src/output.css` (`L758-L761` menghasilkan utility `.leading-\[1\.15\]`).

## Endpoint yang dikonsumsi
- Tidak ada (Static site / landing page).

## Dependency baru
- Tidak ada.

## Cara verifikasi
1. Build Tailwind CSS: `npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css` → selesai 90ms, utility `.leading-\[1\.15\]` terverifikasi ada di `src/output.css` (`L758-L761`).
2. Verifikasi aset: `assets/umficloud.jpg` tersedia (147.007 bytes).
3. Verifikasi skrip inline & i18n via Node (`node --check` + parser `data-i18n`): sintaks JS valid, 63 kunci unik `data-i18n` (66 node DOM) seluruhnya ada di `translations.en` dan `translations.id` (`MISSING_EN: []`, `MISSING_ID: []`).
4. Verifikasi struktur DOM `#projects` & `#contact`: terdapat 6 kartu proyek (`Project 1: UMFI Cloud` s.d. `Project 6: Applied Vision`), tautan `https://umfic.id` menggunakan `target="_blank" rel="noopener noreferrer"`, dan `#contact` memiliki 4 ikon `bi-arrow-right` serta 0 `bi-twitter-x`.

## Status Tinjauan Keamanan & Desain
- Tidak ada raw user inputs, form injection, atau script eksternal baru.
- Tautan eksternal `https://umfic.id` menggunakan `target="_blank" rel="noopener noreferrer"`.
- Perubahan masih uncommitted di branch `feat/add-umfi-cloud-showcase` sesuai `WORK_MODE: solo`.
