# Handoff FE: Perbaikan Navbar Mobile Responsive (T-NAVBAR-MOBILE-FIX)

## Apa yang berubah
- Memperbaiki layout dan positioning navigasi mobile `#nav-menu` dari `absolute -right-5 -top-6 w-screen` menjadi sleek slide-down panel `absolute top-full left-0 w-full` dengan background glassmorphism `bg-zinc-950/95 backdrop-blur-xl border-b border-white/10`. Menghilangkan bug horizontal scrollbar akibat `w-screen`.
- Menjadikan navbar sticky elegan di bagian atas layar: `sticky top-0 z-50 bg-black/90 backdrop-blur-md border-b border-white/10`.
- Menambahkan fungsi toggle ikon reaktif pada `#btn-toggle-nav-menu`: berganti antara `bi-list` (hamburger) dan `bi-x-lg` (close icon) sesuai status buka/tutup menu.
- Memperbaiki bug navigasi `.page-scroll`: menu mobile otomatis menutup ketika salah satu item navigasi diklik (`closeMobileMenu()`), menggantikan kode salah sebelumnya (`$(".ul-menu").removeClass("active")`).
- Menambahkan penanganan klik di luar menu (outside click) dan tombol `Escape` untuk menutup dropdown secara aksesibel.
- Menghitung offset scroll secara dinamis berbasis `navHeight` agar judul section tidak tertutup oleh navbar sticky saat halaman bergulir.

## Endpoint yang dikonsumsi
- Tidak ada (Client-side static portfolio).

## Permintaan ke agen lain
- BE: Tidak ada.
- CI: Tidak ada.

## Dependency baru
- Tidak ada. Menggunakan Bootstrap Icons (`bi-list`, `bi-x-lg`), jQuery 3.7.1 yang sudah terpasang, dan Tailwind CSS v4.

## Token atau preset desain yang ditambah
- Desain mengikuti preferensi `dark-finance` / `modern-clean`:
  - Canvas surface: `bg-black/90`, `bg-zinc-950/95`.
  - Border: hairline `border-white/10`, `border-white/15`, `border-white/5`.
  - Blur: `backdrop-blur-md` dan `backdrop-blur-xl`.
  - Accent: Warm Amber `text-amber-300`, `hover:text-amber-300`.
  - Radius: `rounded-lg` pada tombol toggle.

## Cara verifikasi
1. Buka `index.html` di browser dengan viewport mobile (< 768px, misal 375px atau 390px).
2. Periksa bahwa halaman tidak memiliki horizontal scrollbar (overflow-x bersih).
3. Klik tombol hamburger: menu mobile slide-down muncul rapi tepat di bawah navbar, dan ikon berubah menjadi tanda silang `bi-x-lg`.
4. Klik salah satu item navigasi (misal `#services` atau `#projects`):
   - Menu mobile otomatis tertutup kembali.
   - Ikon berubah kembali menjadi `bi-list`.
   - Halaman bergulir mulus ke section yang dituju dengan posisi tepat di bawah navbar.
5. Buka menu mobile lalu klik area luar atau tekan `Esc`: menu tertutup.
6. Periksa di layar desktop (>= 768px): navbar tampil horizontal di kanan, tombol hamburger tersembunyi.
