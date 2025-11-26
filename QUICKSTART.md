# 🚀 Panduan Cepat - TongHero Landing Page

## Membuka Landing Page

### Opsi 1: Langsung di Browser
1. Buka File Explorer
2. Navigasi ke: `c:\Users\NITRO V 15\OneDrive\Documents\kuliah\semester7\kwirausahaan\tugas 5`
3. Double-click `index.html`
4. Landing page akan terbuka di browser default Anda

### Opsi 2: Menggunakan VS Code Live Server
1. Buka folder proyek di VS Code
2. Install extension "Live Server" (jika belum)
3. Right-click `index.html` → "Open with Live Server"
4. Browser akan otomatis terbuka ke `http://localhost:5500`

### Opsi 3: Terminal/PowerShell
Jalankan salah satu command di bawah:

**Windows (Python built-in):**
```powershell
cd 'c:\Users\NITRO V 15\OneDrive\Documents\kuliah\semester7\kwirausahaan\tugas 5'
python -m http.server 8000
```
Kemudian buka `http://localhost:8000` di browser

**Windows (Node.js jika terinstall):**
```powershell
cd 'c:\Users\NITRO V 15\OneDrive\Documents\kuliah\semester7\kwirausahaan\tugas 5'
npx http-server
```

## 📦 Isi Folder Proyek

```
tugas 5/
├── index.html          ← File utama (buka ini di browser)
├── styles.css          ← Semua styling CSS
├── script.js           ← JavaScript untuk interaktivitas
├── README.md           ← Dokumentasi lengkap
└── QUICKSTART.md       ← File ini (panduan cepat)
```

## ✨ Fitur-Fitur yang Sudah Diimplementasikan

✅ **Hero Section**
- Gradient background biru-hijau
- Mockup phone dengan animasi
- Karakter mascot TongHero
- Tombol CTA yang responsive

✅ **Navigation**
- Sticky navbar dengan logo gradient
- Menu yang smooth
- Hamburger menu untuk mobile
- Smooth scroll antar section

✅ **10 Section Lengkap**
1. Hero Section
2. Tentang Game (Apa itu TongHero?)
3. Jenis-Jenis Sampah
4. Gameplay & Levels
5. Manfaat Edukatif
6. Target Pengguna
7. Cara Bermain
8. Testimoni
9. Final CTA
10. Footer

✅ **Responsivitas**
- Desktop (1024px+)
- Tablet (768px - 1024px)
- Mobile (480px - 768px)
- Small Mobile (<480px)

✅ **Animasi & Interaktivitas**
- Fade-in on scroll
- Floating objects
- Bounce effects
- Ripple button effect
- Parallax scrolling
- Smooth transitions
- Hover effects

✅ **Desain Profesional**
- Color scheme biru (#1E88E5) + hijau (#43A047)
- Font modern (Poppins & Nunito)
- Shadow effects yang subtle
- Card-based layout
- Consistent spacing

## 🎨 Warna-Warna yang Digunakan

```
Biru Utama:        #1E88E5 (Logo, judul, tombol)
Hijau Utama:       #43A047 (Aksen, enviro)
Biru Gelap:        #0D47A1 (Header, footer)
Biru Muda:         #42A5F5 (Hover state)
Hijau Muda:        #66BB6A (Highlight)

Kategori Sampah:
├─ Organik:        #7CB342
├─ Anorganik:      #FF9800
├─ Plastik:        #5C6BC0
├─ Kertas:         #FFA726
├─ B3/Berbahaya:   #E53935
└─ Elektronik:     #6A1B9A
```

## 🔧 Tips Customization

### Mengubah Judul atau Teks
Edit file `index.html`:
```html
<h1 class="hero-title">Judul Baru Anda</h1>
<p class="hero-description">Deskripsi baru anda</p>
```

### Mengubah Warna
Edit file `styles.css` di bagian `:root`:
```css
:root {
    --primary-blue: #WARNA_BARU;
    --primary-green: #WARNA_BARU;
}
```

### Menambah Section Baru
1. Copy struktur section lain
2. Ganti ID, class, dan konten
3. Tambahkan CSS styling di `styles.css`

### Menambah Font Baru
Edit di `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=FontBaru&display=swap" rel="stylesheet">
```

Kemudian update CSS:
```css
body {
    font-family: 'FontBaru', sans-serif;
}
```

## 🧪 Testing Responsivitas

Di Browser (Chrome/Firefox):
1. Buka landing page
2. Tekan `F12` untuk buka DevTools
3. Klik icon "Toggle device toolbar" (Ctrl+Shift+M)
4. Test di berbagai ukuran:
   - iPhone SE (375px)
   - iPad (768px)
   - Desktop (1920px)

## 📊 Performance Tips

- Landing page sudah dioptimasi untuk performa
- CSS minimal dan efisien
- JavaScript vanilla (tidak ada dependency berat)
- Animasi menggunakan CSS (lebih smooth)
- Lazy loading setup sudah tersedia

## 🐛 Troubleshooting

### Landing page tidak muncul
- Pastikan semua 3 file ada di folder yang sama
- Cek bahwa file names benar (case-sensitive di Linux)
- Buka Developer Console (F12) untuk lihat error

### Styling tidak muncul
- Refresh page (Ctrl+F5)
- Clear browser cache
- Cek bahwa `styles.css` path benar di HTML

### Animasi tidak berjalan
- Pastikan JavaScript enabled di browser
- Cek console untuk error messages
- Update browser ke versi terbaru

### Menu hamburger tidak berfungsi di mobile
- Buka DevTools di mobile size
- Cek bahwa `script.js` loaded
- Clear cache dan reload

## 📈 Saran Pengembangan Lanjut

1. **Backend Integration**
   - Connect button ke halaman game
   - Setup email subscription
   - Track user analytics

2. **Dynamic Content**
   - Load testimonial dari database
   - Dynamic level showcase
   - User-generated content

3. **Advanced Features**
   - Dark mode toggle
   - Multi-language support
   - PWA capabilities
   - Analytics integration

4. **Performance**
   - Image optimization
   - CSS minification
   - JavaScript bundling
   - Service worker

## 📞 Bantuan Lebih Lanjut

Jika ada pertanyaan atau butuh bantuan:

1. **Check HTML Structure**
   - Buka `index.html` di text editor
   - Cek semantic markup

2. **Check CSS Styling**
   - Buka `styles.css`
   - Look for color variables
   - Check media queries

3. **Check JavaScript**
   - Buka `script.js`
   - Check console.log messages
   - Verify event listeners

4. **Browser DevTools**
   - Press F12
   - Check Console tab for errors
   - Use Network tab to check resource loading
   - Use Elements tab to inspect HTML

---

## 🎉 Selamat!

Landing page TongHero Anda sudah siap! 

**Berikutnya:**
1. ✅ Buka landing page di browser
2. ✅ Test responsivitas di berbagai device
3. ✅ Coba semua interaksi (hover, click, scroll)
4. ✅ Customize sesuai kebutuhan
5. ✅ Deploy ke hosting (jika diperlukan)

**Tagline TongHero:**
> 🗑️ Belajar pilah sampah dengan satu geseran setiap kali. 🌍

Mari selamatkan bumi sambil bermain! 🌱♻️
