# 🗑️ TongHero - Landing Page

**TongHero** adalah landing page modern dan responsif untuk aplikasi game edukasi bertema lingkungan yang mengajarkan cara memilah sampah dengan cara yang fun dan interaktif.

## 📋 Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Struktur Proyek](#struktur-proyek)
- [Cara Menggunakan](#cara-menggunakan)
- [Desain & Warna](#desain--warna)
- [Responsivitas](#responsivitas)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Customization](#customization)

## ✨ Fitur Utama

### Setiap Bagian Landing Page:

1. **Navigation Bar** 
   - Menu navigasi sticky dengan hover effect
   - Hamburger menu responsif untuk mobile
   - Tombol CTA terintegrasi

2. **Hero Section**
   - Background gradient biru-hijau dengan animasi
   - Mockup phone dengan preview gameplay
   - Karakter maskot hero lingkungan
   - Floating animation trash items
   - Call-to-action buttons yang menarik

3. **Tentang Game Section**
   - 3 card dengan icon dan penjelasan
   - Hover effect dengan shadow dan transform
   - Kombinasi warna biru-hijau

4. **Jenis-Jenis Sampah Section**
   - 6 card untuk kategori sampah berbeda
   - Color-coded untuk setiap jenis sampah
   - Deskripsi lengkap dan tips pengelolaan
   - Hover effect dengan border color change

5. **Gameplay & Level Section**
   - 3 level showcase dengan thumbnail animasi
   - Feature highlights (10+ Level, Mode Tantangan, dll)
   - Tag kesulitan dan rating star

6. **Manfaat Edukatif Section**
   - List 4 manfaat dengan icon
   - Ilustrasi dengan animasi float
   - Layout responsif dengan dua kolom

7. **Target Pengguna Section**
   - 4 card untuk segmen pengguna berbeda
   - Icon dan deskripsi yang jelas
   - Color-coded untuk visual interest

8. **Cara Bermain Section**
   - 5 langkah dengan urutan jelas
   - Icon intuitif untuk setiap langkah
   - Arrow animation antar langkah

9. **Testimoni Section**
   - 3 testimonial dari guru, orang tua, dan siswa
   - Author avatar dan info
   - Quote styling yang elegan

10. **Final CTA Section**
    - Gradient background biru-hijau
    - Tombol prominently styled
    - Tagline yang memorable

11. **Footer**
    - Informasi aplikasi
    - Link navigasi
    - Social media icons
    - Copyright information

## 📁 Struktur Proyek

```
tugas-5/
├── index.html          # File HTML utama
├── styles.css          # File CSS dengan responsive design
├── script.js           # File JavaScript untuk interaktivitas
└── README.md           # Dokumentasi (file ini)
```

## 🚀 Cara Menggunakan

### 1. Membuka Landing Page
- Buka file `index.html` di browser favorit Anda
- Atau buka dengan Live Server jika menggunakan VS Code

### 2. Navigasi
- Gunakan menu navigasi di atas untuk pergi ke section berbeda
- Klik hamburger menu di mobile untuk membuka menu
- Scroll untuk melihat seluruh konten

### 3. Interaksi
- Hover di button untuk melihat efek smooth transition
- Click button akan menampilkan ripple effect
- Scroll akan trigger fade-in animation untuk cards

## 🎨 Desain & Warna

### Palet Warna Utama:
```
Primary Blue:      #1E88E5 (Logo, judul utama)
Primary Green:     #43A047 (Aksen lingkungan)
Dark Blue:         #0D47A1 (Header, footer)
Light Blue:        #42A5F5 (Tombol, hover)
Light Green:       #66BB6A (Highlight, hover)

Warna Kategori Sampah:
- Organik:         #7CB342 (Hijau)
- Anorganik:       #FF9800 (Orange)
- Plastik:         #5C6BC0 (Purple)
- Kertas:          #FFA726 (Orange-light)
- B3/Berbahaya:    #E53935 (Merah)
- Elektronik:      #6A1B9A (Purple-dark)
```

### Font:
- **Primary**: Poppins (Judul, CTA)
- **Secondary**: Nunito (Body text)
- Weight: 300, 400, 600, 700, 800

### Animasi:
- Fade-in on scroll
- Float animation
- Bounce effect
- Ripple on click
- Parallax effect
- Smooth transitions

## 📱 Responsivitas

### Breakpoints:
- **Desktop**: > 1024px (full layout)
- **Tablet**: 768px - 1024px (2 kolom grid)
- **Mobile**: < 768px (1 kolom, hamburger menu)
- **Small Mobile**: < 480px (optimized layout)

### Fitur Responsif:
- ✅ Navigation hamburger menu di mobile
- ✅ Grid auto-fit untuk semua grid layouts
- ✅ Font size yang scalable
- ✅ Touch-friendly buttons dan spacing
- ✅ Image yang responsive
- ✅ Padding dan margin yang adjustable

## 🛠 Teknologi yang Digunakan

### HTML5
- Semantic markup
- Meta tags untuk responsivitas
- Font Awesome icons via CDN
- Google Fonts integration

### CSS3
- CSS Grid dan Flexbox
- CSS Custom Properties (Variables)
- Gradients dan shadows
- Media queries untuk responsivitas
- Animations dan transitions
- Intersection Observer API

### JavaScript (Vanilla)
- DOM manipulation
- Event listeners
- Intersection Observer untuk lazy animation
- Menu toggle functionality
- Scroll effects
- Ripple effect generation
- Smooth scrolling

### External Libraries:
- **Font Awesome 6.4.0** - Icons
- **Google Fonts** - Poppins & Nunito fonts
- **CSS-in-JS** - Ripple effect styling

## ✏️ Customization

### Mengubah Warna:
Edit CSS variables di file `styles.css`:
```css
:root {
    --primary-blue: #1E88E5;
    --primary-green: #43A047;
    /* ... */
}
```

### Mengubah Font:
Update import di HTML atau CSS:
```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;700&display=swap" rel="stylesheet">
```

### Menambah Section Baru:
1. Tambah HTML markup di `index.html`
2. Buat CSS styles di `styles.css`
3. Tambah JavaScript interaktivitas di `script.js` jika perlu

### Mengubah Konten:
- Text: Edit langsung di HTML
- Images: Ganti path di src attribute
- Icons: Gunakan emoji atau Font Awesome

## 📋 Checklist Fitur

- [x] Hero section dengan mockup gameplay
- [x] Tentang game section dengan 3 cards
- [x] Jenis-jenis sampah dengan 6 kategori
- [x] Gameplay showcase dengan 3 level
- [x] Manfaat edukatif section
- [x] Target pengguna section
- [x] Cara bermain dengan 5 langkah
- [x] Testimonial section
- [x] Final CTA section
- [x] Footer dengan links dan social media
- [x] Responsive design (desktop, tablet, mobile)
- [x] Smooth animations dan transitions
- [x] Hamburger menu untuk mobile
- [x] Color-coded design sesuai spesifikasi
- [x] Modern dan friendly UI

## 🎯 SEO & Performance

### Optimizations:
- Semantic HTML untuk better indexing
- Meta description dan viewport tags
- Optimized CSS dan minimal JavaScript
- Smooth animations untuk good UX
- Mobile-first responsive design

### Best Practices:
- Clean code structure
- CSS variables untuk maintainability
- DRY principle untuk styling
- Progressive enhancement
- Accessibility considerations

## 🔗 Link Resources

- [Google Fonts](https://fonts.google.com/)
- [Font Awesome Icons](https://fontawesome.com/)
- [CSS Tricks - Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [MDN - Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)

## 📝 Catatan Pengembang

### Untuk Produksi:
1. Minify CSS dan JavaScript
2. Optimize images
3. Add compression
4. Setup CDN jika diperlukan
5. Add analytics tracking
6. Test di berbagai browser

### Untuk Integrasi:
1. Hubungkan button ke halaman game
2. Add form untuk email/download
3. Integrate dengan backend API
4. Setup payment gateway jika diperlukan
5. Add user authentication

### Untuk Maintenance:
1. Update content secara berkala
2. Monitor performance
3. Update dependencies
4. Fix bugs yang ditemukan user
5. Gather user feedback

## 📞 Support

Jika ada pertanyaan atau feedback tentang landing page TongHero, silakan hubungi tim development.

---

**TongHero** - Belajar pilah sampah dengan satu geseran setiap kali. 🌍♻️

Dibuat dengan ❤️ untuk lingkungan yang lebih baik.
