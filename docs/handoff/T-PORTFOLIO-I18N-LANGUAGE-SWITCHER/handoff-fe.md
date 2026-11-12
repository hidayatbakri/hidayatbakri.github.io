# Handoff FE: T-PORTFOLIO-I18N-LANGUAGE-SWITCHER - Bilingual Language Switcher (EN & ID)

## Apa yang berubah
1. `index.html`:
   - Penambahan atribut `lang="en"` pada tag root `<html>`.
   - Penambahan Language Switcher segmented pill button di Navbar Desktop (`.lang-btn`).
   - Penambahan Language Switcher baris kontrol di dalam menu navigasi Mobile (`#nav-menu`).
   - Penambahan atribut `data-i18n` pada seluruh elemen teks: Navbar, Hero, Ticker Marquee, About (termasuk 3 Value Props & tombol unduh resume), Skills (semua kategori), Services (semua kartu, deskripsi, bullet points, CTA), Projects (semua deskripsi kartu & tautan), dan Contact/Footer.
   - Penulisan teks default hardcoded di HTML dalam Bahasa Inggris (English).
   - Penambahan skrip i18n modular di bagian bawah `index.html` mencakup kamus terjemahan `en` dan `id`, fungsi `setLanguage(lang)`, event listener delegasi, sinkronisasi state tombol, dan integrasi refresh GSAP ScrollTrigger.

## Endpoint yang dikonsumsi
- Tidak ada (Client-side static portfolio, zero network latency).

## Permintaan ke agen lain
- Tidak ada.

## Dependency baru
- Tidak ada (menggunakan vanilla JS + jQuery & GSAP yang sudah terpasang).

## Token atau preset desain yang ditambah
- Desain konsisten dengan preset Obsidian Dark (`bg-zinc-900`, `border-white/10`) dengan aksen Amber (`text-amber-300`, `bg-amber-400/20`, `border-amber-400/40`).

## Cara verifikasi
1. Buka `index.html` di browser (atau via local server `http://localhost/portfolio/portfolio/` / Laragon).
2. Periksa tampilan awal: seluruh teks tampil dalam Bahasa Inggris secara default.
3. Klik tombol `ID` pada Navbar Desktop:
   - Seluruh teks halaman langsung berganti ke Bahasa Indonesia tanpa reload.
   - Atribut `<html lang="id">` terpasang.
   - Tombol `ID` aktif dengan highlight amber.
4. Buka menu hamburger mobile (< 768px):
   - Periksa kontrol bahasa di bagian bawah menu: tombol `ID` terpilih sesuai status desktop.
   - Klik `EN` di mobile: teks kembali ke Bahasa Inggris seketika.
5. Refresh halaman browser: preferensi bahasa tersimpan dan dimuat kembali dari `localStorage`.

## Keputusan & Asumsi
- Kamus terjemahan diletakkan langsung di dalam `index.html` untuk meminimalkan blocking request file JSON eksternal, menjamin performa FCP (First Contentful Paint) dan LCP terbaik tanpa latency HTTP.
- Elemen dengan tag penekanan (seperti `<span>` warna amber dan `<strong>` judul value props) ditangani melalui `.innerHTML` terkurasi secara aman.
