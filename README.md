<!--
  ╔══════════════════════════════════════════════════════════════════════╗
  ║  README profil GitHub — xmriz                                         ║
  ║                                                                      ║
  ║  Prinsip versi ini: semua gambar yang "tergenerate" (statistik, top  ║
  ║  languages, snake) dibuat sendiri oleh GitHub Actions di repo ini    ║
  ║  dan disimpan di branch `output`. Jadi tidak lagi bergantung pada    ║
  ║  server publik (Vercel/Heroku/Netlify) yang sering rate-limit/mati.  ║
  ║                                                                      ║
  ║  Workflow-nya: .github/workflows/profile-assets.yml                  ║
  ╚══════════════════════════════════════════════════════════════════════╝
-->

<!-- ───────────────────────────── HEADER ─────────────────────────────
  PERUBAHAN:
  - Domain lama readme-typing-svg.herokuapp.com → domain resmi
    readme-typing-svg.demolab.com.
  - Background putih (&background=FFFFFF) dihapus → transparan, jadi tidak
    ada lagi "kotak putih" mencolok di dark mode.
  - Pakai <picture> + prefers-color-scheme: teks terang di dark mode,
    teks gelap di light mode. <img> di dalamnya adalah fallback.
-->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
      srcset="https://readme-typing-svg.demolab.com?font=Satisfy&size=52&duration=3000&pause=1200&color=F0F6FC&center=true&vCenter=true&width=600&height=90&lines=Ahmad+Rizki;amriz" />
    <img alt="Ahmad Rizki"
      src="https://readme-typing-svg.demolab.com?font=Satisfy&size=52&duration=3000&pause=1200&color=1F2328&center=true&vCenter=true&width=600&height=90&lines=Ahmad+Rizki;amriz" />
  </picture>

  <!-- Tagline asli dipertahankan, hanya dirapikan jadi satu paragraf. -->
  <p>
    <em>
      Hi there! I'm a lifelong learner passionate about full-stack web development, IoT,
      machine learning, and mobile development. Explore my portfolio for a glimpse into
      my journey and projects at the cutting edge of technology!
    </em>
  </p>

  <!-- ─────────────────────────── SOSIAL ───────────────────────────
    PERUBAHAN:
    - Format badge diganti ke img.shields.io/badge/... (format modern).
    - LinkedIn: logo "linkedin" sudah dihapus dari Simple Icons, makanya
      badge lama tampil tanpa ikon. Sekarang logonya di-embed langsung
      sebagai SVG base64 (logo=data:image/svg+xml;base64,...), jadi
      tidak akan hilang lagi.
    - Warna LinkedIn diperbarui ke warna resmi terbaru (#0A66C2).
    - target="_blank" dihapus dari mailto (tidak ada efeknya di GitHub).
    - Semua badge di-center dan sejajar.
  -->
  <p>
    <a href="https://instagram.com/xmriz">
      <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
    </a>
    <a href="mailto:amrizdev@gmail.com">
      <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
    </a>
    <a href="https://linkedin.com/in/xmriz">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDEgMSAwLTQuMTI1IDIuMDYyIDIuMDYyIDAgMCAxIDAgNC4xMjV6TTcuMTE5IDIwLjQ1MkgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" alt="LinkedIn" />
    </a>
  </p>
</div>

<!-- ─────────────────────── AVATAR KARTUN (DIHAPUS) ───────────────────────
  https://amriz.netlify.app/cartoon.svg sudah tidak bisa diakses, makanya
  tampil sebagai gambar rusak. Kalau file cartoon.svg-nya masih ada,
  taruh di repo ini (misal: assets/cartoon.svg), lalu hapus tanda komentar
  pada baris di bawah. Path relatif = tidak bergantung server luar lagi.

  <p align="center"><img src="./assets/cartoon.svg" height="180" alt="Cartoon avatar" /></p>
-->

---

<!-- ─────────────────────────── TECH STACK ───────────────────────────
  PERUBAHAN:
  - Ikon tetap dari devicon via jsDelivr (CDN, terbukti stabil).
  - Spacer <img width="12" /> (gambar kosong tanpa src) dihapus — itu
    hack yang bisa tampil sebagai ikon rusak. Jarak sekarang pakai &nbsp;.
  - Ukuran dinaikkan 30 → 40 px dan diberi tooltip (title) per ikon.
  - Untuk menambah ikon lain: https://devicon.dev → salin nama folder ikon.
-->
<h3 align="center">🛠️ Tech Stack</h3>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="JavaScript" title="JavaScript" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="40" alt="TypeScript" title="TypeScript" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="Python" title="Python" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" height="40" alt="C++" title="C++" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" height="40" alt="C" title="C" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="40" alt="Java" title="Java" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/haskell/haskell-original.svg" height="40" alt="Haskell" title="Haskell" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg" height="40" alt="PHP" title="PHP" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dart/dart-original.svg" height="40" alt="Dart" title="Dart" />
</p>

---

<!-- ─────────────────────────── GITHUB STATS ───────────────────────────
  PERUBAHAN:
  - github-readme-activity-graph.vercel.app DIHAPUS: instance publiknya
    error, itulah kenapa "Contribution graph" tampil sebagai gambar rusak.
  - Diganti kartu Stats + Top Languages yang di-generate oleh GitHub
    Actions (stats-organization/github-readme-stats-action) dan disimpan
    di branch `output`. Tidak ada request ke server publik saat profil
    dibuka → tidak kena rate limit.
  - Ada versi dark & light (dipilih otomatis lewat <picture>).
  - Jika gambar belum muncul: buka tab Actions → "Generate profile assets"
    → Run workflow (cukup sekali; setelahnya jalan otomatis tiap 12 jam).
-->
<h3 align="center">📊 GitHub Stats</h3>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xmriz/xmriz/output/stats-dark.svg" />
    <img src="https://raw.githubusercontent.com/xmriz/xmriz/output/stats.svg" height="170" alt="GitHub stats" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xmriz/xmriz/output/top-langs-dark.svg" />
    <img src="https://raw.githubusercontent.com/xmriz/xmriz/output/top-langs.svg" height="170" alt="Top languages" />
  </picture>
</p>

---

<!-- ─────────────────────────── SNAKE ───────────────────────────
  PERUBAHAN:
  - Sekarang ada versi dark & light. Sebelumnya hanya satu file
    (snake.svg) yang kotak-kotaknya terlalu gelap di light mode.
  - Nama file baru: github-snake.svg & github-snake-dark.svg, dihasilkan
    oleh workflow yang sama dengan kartu stats.
-->
<h3 align="center">🐍 Contribution Snake</h3>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xmriz/xmriz/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/xmriz/xmriz/output/github-snake.svg" alt="Contribution snake animation" />
  </picture>
</p>

<!-- ─────────────────────────── FOOTER ───────────────────────────
  PERUBAHAN: badge profile views (komarev, masih berfungsi) dipindah ke
  bawah supaya header lebih bersih, warnanya diselaraskan dengan LinkedIn.
-->
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=xmriz&style=for-the-badge&color=0A66C2&label=PROFILE+VIEWS" alt="Profile views" />
</p>
