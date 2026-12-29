# Absensi — Kalkulator Gaji

Kalkulator gaji sederhana: isi jam datang, jam pulang, dan tarif harian. Jam kerja, lembur, dan gaji dihitung otomatis.

**Buka aplikasinya:** https://pmuhammadagus-byte.github.io/absensi/

## Cara pakai

1. Isi jam datang dan jam pulang.
2. Isi tarif harian (Rp).
3. Hasil langsung muncul: jam kerja, lembur, tarif per jam, upah lembur, dan gaji.

## Rumus

- Jam kerja = jam pulang − jam datang (shift malam otomatis dihitung 24 jam)
- Lembur = jam kerja − 9 jam
- Tarif per jam = tarif harian ÷ 9
- Gaji = tarif harian + (lembur × tarif per jam)

## Isi repo

- `index.html` — seluruh aplikasi (HTML, CSS, dan JavaScript dalam satu file)

Tanpa database, tanpa login, tanpa sinkronisasi. Semua hitungan jalan di browser.
