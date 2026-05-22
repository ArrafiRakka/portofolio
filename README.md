# 📁 Portofolio Pribadi — Cara Edit

## Struktur File
```
portfolio/
├── index.html          ← file utama (konten website)
├── styles/
│   └── style.css       ← semua styling
└── images/
    └── profile.jpg     ← foto kamu (taruh di sini)
```

---

## ✅ Checklist Submission Dicoding

- [x] Elemen `<header>`, `<nav>`, `<footer>`, `<main>`, `<article>`, `<aside>`
- [x] Anchor `<a>` di `<nav>` mengarah ke URL profil Dicoding
- [x] Foto ditampilkan di elemen `<aside>` menggunakan `<img>`
- [x] Layout menggunakan **Flexbox**, bukan float
- [x] CSS dipisahkan di file `styles/style.css`
- [x] Semua `<img>` punya `alt` text
- [x] Heading tidak melompat level (h1 → h2 → h3)
- [x] Media Query untuk responsivitas

---

## 🔧 Cara Edit Konten

### 1. Ganti Info Pribadi
Buka `index.html`, cari dan ganti semua teks bertanda `<!-- -->`:

| Yang diganti | Di mana |
|---|---|
| `Nama Lengkap Kamu` | Hero section (h1) |
| `YN` | Logo di header |
| `USERNAME_KAMU` | Semua link Dicoding |
| `USERNAME_GITHUB` | Link GitHub |
| `email@kamu.com` | Link kontak |
| Info di `.profile-detail` | Lokasi, pendidikan, status |

### 2. Ganti Foto Profil
- Taruh foto kamu di folder `images/` dengan nama `profile.jpg`
- Atau ubah `src="images/profile.jpg"` di `<aside>` sesuai nama file foto kamu

### 3. Tambah Proyek Baru
Di dalam `<article id="proyek">`, copy blok `.project-card` dan isi:
```html
<div class="project-card">
  <div class="project-tag">HTML · CSS</div>
  <h3>Nama Proyek Baru</h3>
  <p>Deskripsi proyek kamu.</p>
  <div class="project-links">
    <a href="LINK_DEMO">Demo ↗</a>
    <a href="LINK_GITHUB">GitHub ↗</a>
  </div>
</div>
```

### 4. Tambah Skill
Di dalam `.skills-grid`, copy blok `.skill-item`:
```html
<div class="skill-item">
  <span class="skill-icon">🔧</span>
  <h3>Nama Skill</h3>
  <p>Deskripsi skill kamu.</p>
</div>
```

### 5. Tambah Sertifikat
Di dalam `.cert-list`:
```html
<li>
  <span class="cert-icon">🏆</span>
  <div>
    <strong>Nama Sertifikat</strong>
    <span>Dicoding · 2024</span>
  </div>
</li>
```

---

## 🎨 Cara Ganti Tema Warna

Buka `styles/style.css`, edit variabel di bagian `:root`:

```css
:root {
  --color-bg:      #0d0d14;    /* warna background */
  --color-accent:  #7c6af7;    /* warna aksen utama (ungu) */
  --color-accent-2: #f06292;   /* warna aksen kedua (pink) */
}
```

---

## 🚀 Cara Submit ke Dicoding
1. Zip seluruh folder `portfolio/` 
2. Upload ke Dicoding submission
3. Pastikan `index.html` ada di root folder (bukan di dalam subfolder)
