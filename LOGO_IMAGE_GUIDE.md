📸 CARA MENGGUNAKAN LOGO IMAGE

═══════════════════════════════════════════════════════════════════════

Sekarang logo TongHero bisa menggunakan image! Berikut cara menggunakannya:

═══════════════════════════════════════════════════════════════════════

✅ OPSI 1: MENGGUNAKAN IMAGE LOGO

LANGKAH 1: Siapkan file image logo Anda
─────────────────────────────────────────
• Format: PNG, JPG, SVG, WebP
• Ukuran rekomendasi: 200x100px atau lebih (aspect ratio 2:1)
• Letakkan file image di folder yang sama dengan index.html

Contoh: 
├── index.html
├── styles.css
├── script.js
└── logo.png  ← Letakkan image logo di sini

LANGKAH 2: Edit file index.html
─────────────────────────────────
Buka index.html dengan text editor dan cari bagian logo:

SEBELUM (default dengan emoji):
────────────────────────────────
                <div class="logo">
                    <!-- Uncomment untuk menggunakan image logo -->
                    <!-- <img src="logo.png" alt="TongHero Logo" class="logo-image"> -->
                    
                    <!-- Default: emoji logo -->
                    <span class="logo-icon">🗑️</span>
                    <span class="logo-text">TongHero</span>
                </div>

SESUDAH (dengan image logo):
────────────────────────────
                <div class="logo">
                    <!-- Menggunakan image logo -->
                    <img src="logo.png" alt="TongHero Logo" class="logo-image">
                    
                    <!-- Atau tetap tampilkan text -->
                    <span class="logo-text">TongHero</span>
                </div>

LANGKAH 3: Ganti nama file
──────────────────────────
Jika image Anda bernama berbeda, ubah "logo.png" dengan nama file Anda:

<img src="nama-file-anda.png" alt="TongHero Logo" class="logo-image">

Contoh:
<img src="tonghero-logo.png" alt="TongHero Logo" class="logo-image">
<img src="icon.jpg" alt="TongHero Logo" class="logo-image">
<img src="brand.svg" alt="TongHero Logo" class="logo-image">

LANGKAH 4: Refresh browser
──────────────────────────
• Tekan Ctrl+F5 (hard refresh)
• Logo image akan muncul di navigation bar

═══════════════════════════════════════════════════════════════════════

✅ OPSI 2: LOGO IMAGE + TEXT

Jika ingin tampilkan image logo DAN text "TongHero":

                <div class="logo">
                    <img src="logo.png" alt="TongHero Logo" class="logo-image">
                    <span class="logo-text">TongHero</span>
                </div>

Hasilnya: [logo image] TongHero

═══════════════════════════════════════════════════════════════════════

✅ OPSI 3: LOGO IMAGE SAJA (Tanpa text)

Jika hanya ingin tampilkan image logo:

                <div class="logo">
                    <img src="logo.png" alt="TongHero Logo" class="logo-image">
                </div>

Hasilnya: [logo image]

═══════════════════════════════════════════════════════════════════════

✅ OPSI 4: KEMBALI KE EMOJI (Default)

Jika ingin balik ke emoji logo:

                <div class="logo">
                    <span class="logo-icon">🗑️</span>
                    <span class="logo-text">TongHero</span>
                </div>

═══════════════════════════════════════════════════════════════════════

🎨 CSS STYLING

Logo image sudah di-style dengan:
├─ Height: 50px (auto width)
├─ Object-fit: contain (tetap proporsional)
├─ Hover effect: scale 1.05 (membesar saat di-hover)
├─ Smooth transition: 0.3s

Jika ingin ubah ukuran, edit di styles.css:

Cari: .logo-image
Ubah: height: 50px; 

Contoh ukuran lain:
├─ Kecil: height: 40px;
├─ Normal: height: 50px;
└─ Besar: height: 60px;

═══════════════════════════════════════════════════════════════════════

📝 CONTOH LENGKAP

OPSI A: Image logo + Text
──────────────────────────
<div class="logo">
    <img src="tonghero-logo.png" alt="TongHero Logo" class="logo-image">
    <span class="logo-text">TongHero</span>
</div>

OPSI B: Image logo saja
─────────────────────────
<div class="logo">
    <img src="tonghero-logo.png" alt="TongHero Logo" class="logo-image">
</div>

OPSI C: Image logo + Text (bisa diklik ke homepage)
────────────────────────────────────────────────────
<a href="#" class="logo">
    <img src="tonghero-logo.png" alt="TongHero Logo" class="logo-image">
    <span class="logo-text">TongHero</span>
</a>

═══════════════════════════════════════════════════════════════════════

⚡ TIPS & TRICKS

1. Path image relatif vs absolut:
   ✓ Relatif (recommended): <img src="logo.png">
   ✓ Absolut: <img src="c:\path\to\logo.png">

2. Gunakan format image yang tepat:
   • PNG: Terbaik untuk transparansi
   • SVG: Scalable, ringan, tajam
   • JPG: Baik untuk foto
   • WebP: Modern, file kecil

3. Compress image:
   • Gunakan TinyPNG atau ImageOptim
   • File kecil = loading cepat
   • Rekomendasi: < 100KB

4. Alt text penting:
   • <img src="logo.png" alt="TongHero Logo">
   • Membantu SEO & accessibility

5. Responsive logo:
   Logo sudah responsive, akan menyesuaikan ukuran di mobile

═══════════════════════════════════════════════════════════════════════

🐛 TROUBLESHOOTING

Q: Logo image tidak muncul
A: 
  1. Pastikan nama file benar (case-sensitive)
  2. Pastikan file image ada di folder yang sama
  3. Cek path image di tag img
  4. Hard refresh browser (Ctrl+F5)
  5. Buka DevTools (F12) untuk cek error

Q: Logo terlihat blur/pixelated
A:
  1. Gunakan image dengan resolusi tinggi
  2. Ukuran image setidaknya 2x dari ukuran tampilan
  3. Pertimbangkan gunakan SVG (scalable)

Q: Logo tidak responsive di mobile
A:
  1. CSS sudah diatur untuk responsive
  2. Cek dengan DevTools (F12 → Device Toggle)
  3. Ukuran image auto-adjust sesuai container

Q: Hover effect tidak bekerja
A:
  1. Pastikan CSS sudah tersave
  2. Hard refresh browser (Ctrl+F5)
  3. Cek DevTools untuk error

═══════════════════════════════════════════════════════════════════════

📁 STRUKTUR FILE CONTOH

DENGAN IMAGE LOGO:
──────────────────
tugas 5/
├── index.html        (sudah updated)
├── styles.css        (sudah updated)
├── script.js         (no change)
├── tonghero-logo.png ← Image logo Anda
└── ... (dokumentasi files)

TANPA IMAGE LOGO (DEFAULT):
──────────────────────────
tugas 5/
├── index.html        (emoji logo, no image needed)
├── styles.css
├── script.js
└── ... (dokumentasi files)

═══════════════════════════════════════════════════════════════════════

✨ SEKARANG BISA MEMILIH!

Jika punya image logo:
  ✓ Uncomment tag <img>
  ✓ Letakkan image di folder yang sama
  ✓ Sesuaikan nama file

Jika tidak ada image logo:
  ✓ Gunakan emoji 🗑️ (default)
  ✓ Atau buat design custom

═══════════════════════════════════════════════════════════════════════

Semua sudah siap! Logo sekarang fleksibel untuk image atau emoji! 🎉
