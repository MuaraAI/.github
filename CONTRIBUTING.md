# Panduan Kontribusi MuaraAI

Terima kasih sudah mau berkontribusi. Semua pekerjaan komunitas terjadi lewat pull request di repo publik org [MuaraAI](https://github.com/MuaraAI).

## Alur singkat

1. Pilih atau buat issue di repo yang mau kamu kerjakan, lalu kasih tahu kamu mengerjakannya.
2. Buat branch dari `main` dengan nama `feat/...` atau `fix/...`.
3. Commit memakai format [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`, ...).
4. Pastikan tes lolos (`npm test` atau perintah tes repo itu) sebelum membuka pull request.
5. Buka pull request, isi template, dan tunggu review maintainer.

## Yang dihitung ke target bulanan

- Pull request yang **sudah di-merge** di repo **publik** org MuaraAI. Hitungan per bulan, tanggal 1 sampai akhir bulan waktu WIB.
- Karya Creative: beri label `karya-baru` pada PR-nya.
- Tugas divisi tambahan: beri label `div:creative` atau `div:cybersecurity`.
- Commit langsung ke `main` tidak dihitung.

Target dan tier dijelaskan di [muaraai.com](https://muaraai.com).

## Standar kualitas

- **Tanpa AI mentah.** Output AI wajib dikurasi, diuji, dan dipahami sebelum dikirim.
- **Tanpa secret di repo.** Token, API key, dan password lewat environment variable, tidak pernah di-commit.
- **Satu PR, satu tujuan.** PR kecil dan fokus lebih cepat di-review.
- Kode baru sebaiknya punya tes.

## Keamanan

Menemukan celah? Jangan buka issue atau PR publik. Ikuti [SECURITY.md](SECURITY.md).

## Perilaku

Kami mengikuti [Code of Conduct](CODE_OF_CONDUCT.md).
