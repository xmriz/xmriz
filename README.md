# ──────────────────────────────────────────────────────────────────────────
# .github/workflows/profile-assets.yml
#
# Satu workflow untuk SEMUA gambar dinamis di README profil:
#   - github-snake.svg / github-snake-dark.svg   (animasi snake)
#   - stats.svg / stats-dark.svg                  (kartu GitHub stats)
#   - top-langs.svg / top-langs-dark.svg          (kartu top languages)
#
# Semua file ditulis ke folder dist/, lalu folder itu di-push ke branch
# `output`. README mengambil gambar dari:
#   https://raw.githubusercontent.com/xmriz/xmriz/output/<nama-file>.svg
#
# PENTING: hapus workflow snake yang lama (yang menghasilkan snake.svg).
# Langkah deploy di bawah MENIMPA seluruh isi branch `output`, jadi kalau
# dua workflow jalan, keduanya akan saling menghapus file satu sama lain.
# ──────────────────────────────────────────────────────────────────────────

name: Generate profile assets

on:
  # Jalan otomatis tiap 12 jam (waktu UTC).
  schedule:
    - cron: "0 */12 * * *"
  # Tombol "Run workflow" manual di tab Actions — pakai untuk run pertama.
  workflow_dispatch:
  # Ikut jalan setiap ada push ke main (misal setelah README diubah).
  push:
    branches: [main]

# Izin menulis diperlukan untuk push ke branch `output`.
permissions:
  contents: write

# Kalau ada dua run bersamaan, yang lama dibatalkan supaya push tidak bentrok.
concurrency:
  group: profile-assets
  cancel-in-progress: true

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      # ── 1. Snake ────────────────────────────────────────────────────────
      # Membaca grafik kontribusi dan membuat animasi snake.
      # `?palette=github-dark` = warna kotak yang pas untuk dark mode.
      - name: Generate snake
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      # ── 2. Kartu stats ──────────────────────────────────────────────────
      # Pengganti github-readme-stats.vercel.app (instance publiknya sudah
      # tidak dirawat & sering kena rate limit). Kartu dibuat di sini memakai
      # GITHUB_TOKEN bawaan, hasilnya file SVG statis.
      #   show_icons          → ikon di tiap baris
      #   include_all_commits → hitung semua commit, bukan cuma tahun ini
      #   hide_border         → tanpa bingkai, menyatu dengan halaman
      #   bg_color=00000000   → background transparan
      - name: Stats card (light)
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: stats
          options: username=${{ github.repository_owner }}&show_icons=true&include_all_commits=true&hide_border=true&bg_color=00000000&theme=default
          path: dist/stats.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Stats card (dark)
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: stats
          options: username=${{ github.repository_owner }}&show_icons=true&include_all_commits=true&hide_border=true&bg_color=00000000&theme=github_dark
          path: dist/stats-dark.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      # ── 3. Kartu top languages ──────────────────────────────────────────
      #   layout=compact → bar warna + legenda ringkas
      #   langs_count=8  → tampilkan 8 bahasa teratas
      #   Mau menyembunyikan bahasa tertentu? tambahkan mis. &hide=html,css
      - name: Top languages card (light)
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: top-langs
          options: username=${{ github.repository_owner }}&layout=compact&langs_count=8&hide_border=true&bg_color=00000000&theme=default
          path: dist/top-langs.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Top languages card (dark)
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: top-langs
          options: username=${{ github.repository_owner }}&layout=compact&langs_count=8&hide_border=true&bg_color=00000000&theme=github_dark
          path: dist/top-langs-dark.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      # ── 4. Push semua file ke branch `output` ───────────────────────────
      # Isi branch `output` diganti seluruhnya dengan isi folder dist/.
      - name: Push assets to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
