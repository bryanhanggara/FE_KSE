# KSE Universitas Sriwijaya - Website Portal

Website resmi untuk **Paguyuban Karya Salemba Empat (PKSE) Universitas Sriwijaya**. Portal web ini menyediakan informasi tentang organisasi, program kerja, berita, dokumen, dan fitur feedback untuk seluruh anggota Beswan PKSE UNSRI.

## 📋 Daftar Isi

- [Tentang Project](#-tentang-project)
- [Fitur Utama](#-fitur-utama)
- [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
- [Struktur Project](#-struktur-project)
- [Halaman yang Tersedia](#-halaman-yang-tersedia)
- [Instalasi & Menjalankan](#-instalasi--menjalankan)
- [Struktur Halaman](#-struktur-halaman)
- [Styling & Design](#-styling--design)
- [Responsive Design](#-responsive-design)
- [Browser Support](#-browser-support)
- [Kontribusi](#-kontribusi)
- [Lisensi](#-lisensi)

## 🎯 Tentang Project

Website ini merupakan portal resmi untuk **Paguyuban Karya Salemba Empat Universitas Sriwijaya (PKSE UNSRI)**, yang menyediakan berbagai informasi dan layanan untuk seluruh anggota Beswan KSE.

### Organisasi
Paguyuban KSE adalah wadah bagi seluruh penerima beasiswa KSE untuk saling berkolaborasi dan membangun ikatan kekeluargaan. Beasiswa KSE diberikan oleh Yayasan Karya Salemba Empat (KSE) yang tersebar di 35 universitas di seluruh Indonesia dan telah memberikan manfaat kepada lebih dari 12.000 penerima beasiswa.

## ✨ Fitur Utama

- 🏠 **Homepage** - Halaman utama dengan hero section dan informasi organisasi
- 👥 **About Us** - Profil organisasi, visi misi, dan struktur kepengurusan
- 📋 **Program Kerja** - Daftar program kerja dan kegiatan paguyuban
- 📰 **Blog & News** - Berita dan informasi terkini dari paguyuban
- 📄 **Publikasi & Dokumen** - SOP dan dokumen resmi yang dapat diunduh
- 💬 **Criticare** - Platform feedback dan aspirasi untuk anggota Beswan
- 📱 **Responsive Design** - Optimized untuk semua perangkat (mobile, tablet, desktop)
- 🎨 **Modern UI/UX** - Desain yang clean, modern, dan user-friendly

## 🛠 Teknologi yang Digunakan

- **HTML5** - Struktur markup
- **CSS3** - Styling dan layout
- **Bootstrap 5.2.3** - Framework CSS untuk responsive grid dan components
- **JavaScript (Vanilla)** - Interaktivitas dan mobile menu toggle
- **Google Fonts** - Typography (Cinzel Decorative, Figtree)

## 📁 Struktur Project

```
FE_KSE/
├── index.html              # Halaman utama
├── about-us.html           # Halaman About Us
├── proker.html             # Halaman Program Kerja
├── detail-proker.html      # Halaman Detail Program Kerja
├── news.html               # Halaman Blog & News
├── news-detail.html        # Halaman Detail News
├── dokumen.html            # Halaman Publikasi & Dokumen
├── criticare.html          # Halaman Criticare
├── style.css               # File CSS utama
├── README.md               # Dokumentasi project
└── asset/
    └── img/                # Folder untuk images
        ├── LOGO POLOSAN.png
        ├── FRAME BPH.png
        ├── FRAME BPH (1-22).png
        └── ... (gambar lainnya)
```

## 📄 Halaman yang Tersedia

### 1. **Home (index.html)**
- Hero section dengan title dan CTA
- Statistics section (Beswan Aktif, Departemen, dll)
- About section dengan images
- Section lainnya

### 2. **About Us (about-us.html)**
- Deskripsi tentang Beasiswa KSE dan Paguyuban
- Vision & Mission cards
- Struktur Kepengurusan dengan profile cards (BPH, BPH COMEV, MEDINFO, RIEDU, INTERNAL, EKSTERNAL, PIC COMEV)

### 3. **Program Kerja (proker.html)**
- Daftar program kerja dan kegiatan
- Card layout dengan image overlay
- Informasi tanggal kegiatan

### 4. **Detail Program Kerja (detail-proker.html)**
- Gallery images dari kegiatan
- Deskripsi lengkap program kerja
- Detail informasi kegiatan

### 5. **Blog & News (news.html)**
- Daftar berita dan informasi
- Date overlay pada setiap card
- Grid layout yang responsive

### 6. **Publikasi & Dokumen (dokumen.html)**
- List dokumen yang dapat diunduh
- Icon dokumen dan download button
- SOP dan dokumen resmi organisasi

### 7. **Criticare (criticare.html)**
- Form untuk mengirim feedback dan aspirasi
- Kolom identitas opsional (anonim friendly)
- Safe space untuk seluruh Beswan menyuarakan pendapat

## 🚀 Instalasi & Menjalankan

### Prerequisites
Tidak ada dependencies khusus yang perlu diinstall. Project ini menggunakan CDN untuk Bootstrap dan Google Fonts.

### Langkah-langkah

1. **Clone atau download repository**
   ```bash
   git clone <repository-url>
   cd FE_KSE
   ```

2. **Buka file HTML**
   - Buka file `index.html` di browser untuk melihat halaman utama
   - Atau gunakan live server untuk development

3. **Menggunakan Live Server (Opsional)**
   ```bash
   # Install live-server secara global (jika belum ada)
   npm install -g live-server
   
   # Jalankan live server
   live-server
   ```
   
   Atau menggunakan VS Code extension "Live Server"

4. **Akses di Browser**
   - Buka browser dan akses: `http://localhost:5500` (atau port yang ditentukan)

## 🎨 Struktur Halaman

Setiap halaman memiliki struktur yang konsisten:

1. **Header/Navigation** - Sticky navigation dengan hamburger menu untuk mobile
2. **Main Content** - Konten utama setiap halaman
3. **Footer** - Informasi organisasi, alamat, dan social media

### Navigation
- Home
- About Us
- Programs (Program Kerja)
- Blog (Blog & News)
- Dokumen (Publikasi & Dokumen)
- Absen Kegiatan
- Criticare Forum
- CritiCare (Button)

## 🎨 Styling & Design

### Color Palette
```css
--primary-color: #CC3264    /* Pink */
--orange-color: #FF8C42     /* Orange */
--accent-color: #FFA94D     /* Accent Orange */
--bg-light: #F5F3F0         /* Light beige background */
--bg-pink: #FFE5EC          /* Light pink background */
--text-dark: #000000        /* Black text */
--text-white: #FFFFFF       /* White text */
--text-gray: #333333        /* Gray text */
```

### Typography
- **Heading Font**: Cinzel Decorative (Google Fonts)
- **Body Font**: Figtree (Google Fonts)

### Components
- **Buttons**: Rounded corners dengan hover effects
- **Cards**: Shadow effects dengan hover transform
- **Forms**: Modern input styling dengan focus states
- **Navigation**: Responsive hamburger menu untuk mobile

## 📱 Responsive Design

Website ini fully responsive dengan breakpoints:

- **Desktop** (≥992px): Full layout dengan 3-4 kolom
- **Tablet** (768px - 991px): 2 kolom layout
- **Mobile** (<768px): 1 kolom layout dengan hamburger menu

### Mobile Features
- Hamburger menu dengan slide animation
- Touch-friendly buttons dan links
- Optimized images untuk mobile
- Prevent zoom pada images di mobile

## 🌐 Browser Support

Website ini kompatibel dengan:
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Catatan Penting

### Images
- Semua gambar placeholder menggunakan `FRAME BPH (1-22).png`
- Ganti dengan gambar asli sesuai kebutuhan
- Pastikan gambar dioptimasi untuk web (format JPG/PNG, size yang wajar)

### Form Handling
- Form di `criticare.html` saat ini hanya menampilkan alert
- Untuk production, perlu backend integration untuk menyimpan data
- Setup form validation dan submission handler sesuai kebutuhan

### Links
- Beberapa link navigation masih menggunakan anchor (`#`) untuk halaman yang belum dibuat
- Update links sesuai dengan halaman yang sudah tersedia

## 🔧 Development Tips

### Mengubah Warna
Edit variabel CSS di `style.css`:
```css
:root {
    --primary-color: #CC3264;  /* Ganti warna pink utama */
    --orange-color: #FF8C42;   /* Ganti warna orange */
}
```

### Menambah Halaman Baru
1. Buat file HTML baru
2. Copy struktur dari halaman yang sudah ada (header + footer)
3. Update navigation links
4. Tambahkan custom CSS jika diperlukan

### Customization
- Logo: Ganti `asset/img/LOGO POLOSAN.png`
- Images: Update path gambar di HTML
- Content: Edit konten langsung di HTML

## 📞 Kontak & Support

**Paguyuban Karya Salemba Empat Universitas Sriwijaya**

- **Alamat**: Jl. Sarjana, Timbangan, Kecamatan Indralaya Utara, Kabupaten Ogan Ilir, Sumatera Selatan 30862
- **Instagram**: [Link Instagram]

## 📄 Lisensi

Project ini dibuat untuk **Paguyuban Karya Salemba Empat Universitas Sriwijaya**. Hak cipta dilindungi.

## 👥 Credits

- **Organisasi**: Paguyuban Karya Salemba Empat Universitas Sriwijaya
- **Development**: [Your Name/Team]
- **Design**: Based on organizational branding

---

**Made with ❤️ for PKSE UNSRI**

