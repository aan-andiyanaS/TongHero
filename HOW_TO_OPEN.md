# ▶️ CARA MEMBUKA LANDING PAGE TONGHERO

## 3 Cara Termudah untuk Membuka Landing Page

### ✅ Cara 1: Langsung Buka File (PALING MUDAH)

**Langkah-langkah:**

1. **Buka File Explorer** (Windows)
   - Tekan `Windows + E`
   - Atau klik folder icon di taskbar

2. **Navigate ke folder proyek**
   ```
   Ketik path ini di address bar:
   c:\Users\NITRO V 15\OneDrive\Documents\kuliah\semester7\kwirausahaan\tugas 5
   ```
   
   Atau klik-klik folder:
   - OneDrive → Documents
   - kuliah → semester7
   - kwirausahaan → tugas 5

3. **Double-click `index.html`**
   - Browser default Anda akan terbuka otomatis
   - Landing page siap dilihat! 🎉

✨ **Done! Selesai!** Tidak perlu install apa-apa!

---

### ✅ Cara 2: Menggunakan VS Code (RECOMMENDED untuk Development)

**Persiapan:**

1. **Download & Install VS Code**
   - Buka: https://code.visualstudio.com/
   - Download dan install

2. **Install Extension "Live Server"**
   - Buka VS Code
   - Tekan `Ctrl+Shift+X` (Extensions)
   - Cari "Live Server"
   - Klik "Install" (dari Ritwick Dey)

**Membuka Landing Page:**

1. **Buka folder di VS Code**
   - File → Open Folder
   - Pilih folder `tugas 5`

2. **Right-click `index.html`**
   - Pilih "Open with Live Server"
   - Browser akan otomatis terbuka di `http://localhost:5500`

✨ **Keuntungan:** Setiap kali Anda save file, browser otomatis refresh! Perfect untuk development.

---

### ✅ Cara 3: Terminal/PowerShell (Untuk Advanced)

**Persiapan:** Python harus terinstall (biasanya sudah ada di Windows 10+)

**Langkah-langkah:**

1. **Buka PowerShell**
   - Tekan `Windows + X`
   - Pilih "Windows PowerShell" (atau "Terminal")

2. **Navigate ke folder proyek**
   ```powershell
   cd 'c:\Users\NITRO V 15\OneDrive\Documents\kuliah\semester7\kwirausahaan\tugas 5'
   ```

3. **Jalankan local server**
   ```powershell
   python -m http.server 8000
   ```

4. **Buka browser**
   - Ketik: `http://localhost:8000`
   - Tekan Enter
   - Landing page terbuka! 🎉

5. **Untuk stop server**
   - Tekan `Ctrl + C` di PowerShell

---

## 🎯 Pilihan Mana yang Terbaik?

| Metode | Kemudahan | Untuk | Waktu Setup |
|--------|----------|-------|------------|
| **Cara 1** | ⭐⭐⭐⭐⭐ | Melihat cepat, preview | < 1 menit |
| **Cara 2** | ⭐⭐⭐⭐ | Development, editing | 5 menit |
| **Cara 3** | ⭐⭐⭐ | Advanced, learning | 2 menit |

### Rekomendasi:
- **Pertama kali?** → Gunakan **Cara 1**
- **Mau edit code?** → Gunakan **Cara 2** (dengan VS Code + Live Server)
- **Sudah experience?** → Gunakan **Cara 3** (terminal)

---

## 🧭 Setelah Landing Page Terbuka...

### Cek Fitur-Fitur:

✅ **Scroll ke bawah** - Lihat semua 11 section
✅ **Klik menu di atas** - Navigate ke section berbeda
✅ **Klik tombol biru/hijau** - Lihat hover effect
✅ **Ubah ukuran browser** - Test responsivitas
✅ **Tekan F12** - Lihat code & inspect element

### Test Responsivitas (Penting!):

Setelah landing page terbuka:

1. **Tekan `F12`** - Buka Developer Tools
2. **Tekan `Ctrl + Shift + M`** atau klik device icon
3. **Toggle device toolbar** akan aktif
4. **Test di berbagai ukuran:**
   - iPhone SE (375px)
   - iPad (768px)
   - Desktop (1920px)

✨ Semua harus terlihat bagus dan responsive!

---

## ❌ Jika Landing Page Tidak Terbuka...

### Problem 1: File Tidak Ditemukan
**Solusi:**
- Pastikan ketiga file ada di folder yang sama:
  - ✅ index.html
  - ✅ styles.css
  - ✅ script.js
- Cek ejaan filename (case-sensitive)

### Problem 2: Styling Tidak Muncul (Hanya Text)
**Solusi:**
- Refresh browser dengan `Ctrl + F5` (hard refresh)
- Clear cache browser
- Cek bahwa `styles.css` ada di folder

### Problem 3: Hamburger Menu Tidak Berfungsi
**Solusi:**
- Tekan F12, cek console untuk error
- Pastikan `script.js` loaded
- Refresh page dengan `Ctrl + F5`

### Problem 4: Browser Lama/Tidak Support
**Solusi:**
- Update browser ke versi terbaru
- Coba browser lain (Chrome, Firefox, Safari, Edge)
- Landing page compatible dengan semua modern browser

---

## 📱 Testing di Mobile Device (Optional)

### Jika Ingin Test di Smartphone Nyata:

**Setup:**
1. PC dan smartphone harus di WiFi yang sama
2. Di PowerShell, jalankan:
   ```powershell
   python -m http.server 8000
   ```
3. Cari IP address PC Anda:
   ```powershell
   ipconfig
   # Cari "IPv4 Address" yang dimulai 192.168...
   ```

4. Di smartphone, buka browser:
   ```
   http://192.168.x.x:8000
   ```
   (ganti x.x dengan IP Anda)

✨ Sekarang bisa test di smartphone untuk real mobile experience!

---

## 🎨 Customization Cepat (Setelah Terbuka)

### Ingin Ubah Warna?
1. Tekan `F12`
2. Klik inspector icon (kiri atas DevTools)
3. Pilih elemen yang ingin dilihat codenya
4. Edit CSS di DevTools untuk preview real-time

### Ingin Ubah Text?
1. Buka `index.html` dengan text editor
2. Edit text yang ingin diubah
3. Save file
4. Refresh browser (`F5` atau `Ctrl+F5`)

---

## 🚀 Next Steps Setelah Explore

1. **✅ Buka landing page** ← Anda di sini
2. **→ Baca dokumentasi** - Buka [QUICKSTART.md](QUICKSTART.md)
3. **→ Understand code** - Baca [README.md](README.md)
4. **→ Customize** - Edit HTML/CSS/JS
5. **→ Deploy** - Upload ke hosting

---

## 📞 Bantuan Lebih Lanjut

| Pertanyaan | Jawaban/Dokumentasi |
|-----------|-------------------|
| Saya mau edit code | Baca [README.md](README.md#%EF%B8%8F-customization) |
| Saya mau tahu struktur | Baca [README.md](README.md#struktur-proyek) |
| Saya mau ganti warna | Baca [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) |
| Saya punya error | Baca [QUICKSTART.md](QUICKSTART.md#🐛-troubleshooting) |
| Saya mau deploy | Baca [IMPLEMENTATION_TIPS.md](IMPLEMENTATION_TIPS.md) |

---

## ✨ Selamat!

Anda sudah siap untuk membuka dan explore **TongHero Landing Page!** 🎉

### Pilih salah satu cara di atas dan mulai:

🔵 **Cara 1** - File Explorer (paling mudah)
🟢 **Cara 2** - VS Code (untuk development)
🟡 **Cara 3** - Terminal (untuk advanced)

Mari buat pengalaman terbaik untuk TongHero! 🌍♻️

---

**Tagline:**
> 🗑️ Belajar pilah sampah dengan satu geseran setiap kali! 🌍

Happy exploring! 🚀✨
