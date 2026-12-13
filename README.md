# MARVEL DARI NOL | TIO APP

Paket website statis 12 halaman, adaptasi reader TBBS V21. Jangan gabungkan dengan repository mcu-archive yang sedang aktif.

## GitHub Pages
1. Buat repository public baru bernama `marvel-dari-nol`.
2. Ekstrak ZIP. Salin seluruh isi ke root repository, termasuk `.nojekyll`, folder `pages` dan `thumbs`.
3. Commit lalu Push/Publish.
4. Settings > Pages > Deploy from a branch > main > / (root) > Save.
5. Setelah deploy, buka URL yang muncul di Settings > Pages. URL usulan: https://tio-app.github.io/marvel-dari-nol/

## Perilaku
- HP: satu halaman portrait, fullscreen dua halaman landscape (simulasi bila native tidak didukung), tombol rotasi manual. Desktop dua halaman.
- Background emerald, tekstur kosong dan pinggiran kertas gelap. Gambar PDF asli tidak diubah.
- Saweria: pertama 30 detik aktif + 1 halaman. Kedua saat halaman 10 atau lebih terlihat, dengan jeda minimal 45 detik sejak prompt sebelumnya ditutup. Jika pembaca langsung mencapai halaman 10 sebelum prompt pertama, prompt akhir diprioritaskan. Maksimal sekali masing-masing per sesi tab, tanpa banner. Klik dukungan tidak menonaktifkan prompt berikutnya.
- Google Analytics G-LYB9PVCTSQ, pilihan izin analytics tetap opsional. Custom events menyertakan book_id=marvel_dari_nol. Gunakan jalur halaman di laporan GA4 untuk membedakan buku. Parameter book_id bisa dijadikan custom dimension bila diperlukan. Data lokal buku disimpan dengan namespace mcu.beginner tersendiri.
- Tidak menyertakan PDF, tombol download, atau akses berbayar. Gambar web tetap dapat disalin melalui browser.
- Referensi dan tautan dalam PDF dipertahankan, termasuk tautan ke buku pertama.

Tes lokal: `python -m http.server 8000` di root, buka http://localhost:8000.
