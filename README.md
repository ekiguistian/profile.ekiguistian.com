# profile.ekiguistian.com

Situs portofolio statis Eki Guistian. Halaman disajikan dari file HTML, CSS, dan JavaScript; Tailwind sudah dikompilasi menjadi CSS statis untuk aaPanel.

## Struktur

- `index.html` — seluruh bagian halaman dan metadata SEO
- `assets/css/tailwind.input.css` — input Tailwind CSS 4.3.5 beserta token desain (`@theme`) dan animasi hero
- `assets/css/tailwind.min.css` — CSS Tailwind terkompilasi yang dipakai halaman
- `assets/js/main.js` — navigasi seluler dan tahun footer
- `assets/img/favicon.svg` — ikon situs

## Desain

Seluruh tata letak ditulis dengan utility class Tailwind langsung di `index.html`; tidak ada lagi file CSS kustom terpisah. Identitas visualnya diambil dari pekerjaan FTTH:

- **Warna** — navy `ink` (#13233a), kuning jaket patch cord `jacket` (#f5c518), dan 12 warna kode serat optik TIA-598 (`fiber-blue`, `fiber-orange`, …) sebagai penanda kategori dan titik linimasa.
- **Huruf** — Archivo dari Google Fonts; judul memakai lebar *expanded* (`[font-stretch:125%]`).
- **Gerak** — satu animasi saat halaman dibuka: serat di ilustrasi hero tergambar menuju patch panel. Animasi dimatikan bila pengguna memilih *reduced motion*.

## Data profil

Bagian pendidikan, pengalaman kerja, dan usaha telah diisi dari informasi pemilik situs, termasuk peran Komisaris & Network Engineer di PT Synergi Antar Sahabat sejak 2024.

Proyek yang ditampilkan hanya **Mynet Billing**, sistem billing open source untuk pemain RT/RW Net dan ISP yang sedang dikembangkan. AI tetap ditandai sebagai area eksplorasi, bukan klaim pengalaman atau keahlian.

Ikon memakai Font Awesome Free 7.3.1 melalui [jsDelivr](https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@7.3.1/css/fontawesome.min.css). Tailwind Play CDN tidak dipakai di produksi; utility CSS dikompilasi dan disimpan lokal agar halaman aaPanel tidak perlu menjalankan JavaScript Tailwind di browser.

## Menjalankan lokal

Buka `index.html` melalui server statis lokal. Jika mengubah utility class Tailwind, unduh executable Windows x64 dari [release Tailwind CLI v4.3.5](https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5), lalu kompilasi ulang:

```powershell
tailwindcss-windows-x64.exe -i assets/css/tailwind.input.css -o assets/css/tailwind.min.css --minify
```

File `tailwind.min.css` sudah tersedia di repository, sehingga server produksi hanya perlu menyajikan file statis.

## Deploy melalui aaPanel

Situs ini berupa file statis dan dilayani melalui aaPanel. Pull isi repository ke document root domain `profile.ekiguistian.com`, dengan `index.html` berada di root. Server produksi tidak memerlukan Node.js atau runtime PHP. Atur DNS domain dan sertifikat HTTPS dari aaPanel sesuai konfigurasi server.

## Dukungan anda berarti bagi saya untuk mengembangkan dan menemukan lebih banyak inspirasi.

[Traktir Eki Segelas Kopi](https://app.midtrans.com/payment-links/b45ec2c9-80f7-4dd8-b2e9-e18d430d192e-7l5NTR4t)

<a href="https://app.midtrans.com/payment-links/b45ec2c9-80f7-4dd8-b2e9-e18d430d192e-7l5NTR4t">
  <img src="./G025119549_Payment_Link_b45ec2c9-80f7-4dd8-b2e9-e18d430d192e-7l5NTR4t.png" alt="QR Traktir Eki Segelas Kopi" width="320" />
</a>
