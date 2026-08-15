# PRD — Personal Portfolio Website

**Tech Stack:** Astro + Tailwind CSS
**Owner:** Tuan Muda
**Type:** Personal Branding & Portfolio Website
**Version:** 1.0
**Status:** Draft

---

# 1. Latar Belakang

Di era digital, portofolio personal bukan hanya tempat menyimpan hasil karya, tetapi juga representasi identitas profesional seseorang. Website portofolio berfungsi sebagai media branding, validasi kemampuan, serta sarana membangun kredibilitas di dunia teknologi.

Website ini akan digunakan sebagai pusat identitas digital yang menampilkan profil, kemampuan, pengalaman, proyek, dan kontak profesional secara modern, cepat, responsif, dan elegan.

Framework Astro dipilih karena performanya yang ringan, SEO-friendly, dan cocok untuk website statis modern. Tailwind CSS digunakan untuk mempercepat pengembangan UI dengan desain fleksibel dan konsisten.

---

# 2. Tujuan Produk

Tujuan utama website portofolio ini adalah:

- Membangun personal branding profesional.
- Menampilkan project dan kemampuan teknis secara terstruktur.
- Menjadi media showcase untuk recruiter, client, maupun relasi profesional.
- Menjadi pusat identitas digital yang terhubung dengan GitHub, LinkedIn, dan media sosial lainnya.
- Menampilkan kesan modern, clean, dan premium.

---

# 3. Target Pengguna

## Primary Users

- Recruiter perusahaan teknologi
- HRD
- Client freelance
- Developer lain
- Komunitas teknologi

## Secondary Users

- Teman kuliah
- Dosen
- Pengunjung umum

---

# 4. Goals & Success Metrics

| Goals                      | Metrics                                              |
| -------------------------- | ---------------------------------------------------- |
| Website tampil profesional | Feedback positif dari recruiter/client               |
| Performa cepat             | Lighthouse score > 90                                |
| Mudah diakses mobile       | Fully responsive                                     |
| Meningkatkan kredibilitas  | Visitor dapat melihat project dan skill dengan jelas |
| Mempermudah networking     | Visitor menghubungi melalui contact section          |

---

# 5. Tech Stack

## Frontend

- Astro
- Tailwind CSS
- TypeScript (optional)
- Icon Library: Lucide Icons

## Deployment

- Vercel / Netlify

## Version Control

- Git + GitHub

---

# 6. Konsep Desain

## Design Style

- Modern
- Minimalist
- Elegant
- Corporate Personal Branding
- Clean Developer Aesthetic

## Nuansa Visual

- Dark mode dominant
- Soft gradient
- Glassmorphism ringan
- Smooth animation
- Spacious layout

## Warna Utama

| Warna              | Fungsi      |
| ------------------ | ----------- |
| Black / Slate      | Background  |
| White              | Text        |
| Blue / Cyan Accent | Highlight   |
| Purple Gradient    | Hero Accent |

---

# 7. Struktur Halaman

## 7.1 Home / Landing Page

### Tujuan

Memberikan first impression yang kuat.

### Isi

- Hero section
- Nama lengkap
- Role/title
- Short introduction
- CTA button
- Social links
- Foto atau ilustrasi personal

### CTA

- View Projects
- Contact Me
- Download CV

---

## 7.2 About Section

### Isi

- Deskripsi diri
- Journey sebagai developer
- Passion di bidang teknologi
- Fokus pembelajaran saat ini

### Optional

- Timeline perjalanan belajar
- Education history

---

## 7.3 Skills Section

### Tujuan

Menampilkan kemampuan teknis.

### Kategori

- Frontend
- Backend
- Tools
- UI/UX
- Version Control

### Contoh Skill

- HTML
- CSS
- JavaScript
- Vue
- Astro
- Tailwind CSS
- Laravel
- Git
- Figma

---

## 7.4 Projects Section

### Tujuan

Menampilkan hasil karya terbaik.

### Informasi Tiap Project

- Thumbnail
- Nama project
- Deskripsi singkat
- Tech stack
- Live demo
- GitHub repository
- Status project

### Fitur

- Hover animation
- Filter kategori
- Responsive card layout

---

## 7.5 Experience Section (Optional)

### Isi

- Organisasi
- Freelance
- Internship
- Event teknologi
- Moderator / kepanitiaan

---

## 7.6 Contact Section

### Tujuan

Mempermudah komunikasi profesional.

### Isi

- Email
- LinkedIn
- GitHub
- Instagram (optional)
- Contact form

---

# 8. Functional Requirements

| ID    | Requirement                                    |
| ----- | ---------------------------------------------- |
| FR-01 | Website harus responsive                       |
| FR-02 | Website memiliki navigasi smooth scroll        |
| FR-03 | User dapat melihat daftar project              |
| FR-04 | User dapat membuka link demo project           |
| FR-05 | User dapat menghubungi melalui contact section |
| FR-06 | Website memiliki dark mode                     |
| FR-07 | Website memiliki animasi ringan                |
| FR-08 | SEO optimization diterapkan                    |

---

# 9. Non-Functional Requirements

| Category        | Requirement                 |
| --------------- | --------------------------- |
| Performance     | Fast loading                |
| Accessibility   | Semantic HTML               |
| Security        | No sensitive data exposed   |
| Maintainability | Struktur folder rapi        |
| Scalability     | Mudah menambah project baru |

---

# 10. SEO Requirements

- Meta title unik
- Meta description
- Open Graph image
- Sitemap
- robots.txt
- Semantic heading structure
- Optimized image assets

---

# 11. Folder Structure Recommendation

```bash
src/
├── components/
├── layouts/
├── pages/
├── sections/
├── styles/
├── data/
├── assets/
└── content/
```

---

# 12. Komponen Utama

| Component   | Fungsi              |
| ----------- | ------------------- |
| Navbar      | Navigasi halaman    |
| Hero        | First impression    |
| ProjectCard | Menampilkan project |
| SkillBadge  | Menampilkan skill   |
| Footer      | Informasi akhir     |
| SocialLinks | Link media sosial   |

---

# 13. Animasi & Interaction

## Interaction

- Hover card
- Fade-in section
- Smooth scrolling
- Active navbar indicator

## Animation Tools

- AOS
- Framer Motion alternatif Astro
- CSS animation ringan

---

# 14. Responsiveness

## Breakpoints

| Device        | Support |
| ------------- | ------- |
| Mobile        | Yes     |
| Tablet        | Yes     |
| Desktop       | Yes     |
| Large Monitor | Yes     |

---

# 15. Future Development

## Next Features

- Blog system
- CMS integration
- Multi-language
- Visitor analytics
- Project detail page
- Guestbook
- Theme switcher
- Dynamic content from Markdown

---

# 16. Risk Analysis

| Risk                   | Solution                        |
| ---------------------- | ------------------------------- |
| Design terlalu biasa   | Gunakan visual hierarchy kuat   |
| Performance menurun    | Optimasi image dan lazy loading |
| Project kurang menarik | Fokus pada kualitas showcase    |
| Mobile UI berantakan   | Mobile-first approach           |

---

# 17. Final Vision

Website ini bukan sekadar kumpulan project, tetapi representasi profesional dari identitas seorang developer modern. Fokus utama produk adalah menghadirkan kesan elegan, cepat, dan terpercaya, sekaligus menunjukkan kemampuan teknis serta perjalanan belajar secara autentik dan terstruktur.
