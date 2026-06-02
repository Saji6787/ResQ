[Peta Jalan Proyek: Pembuat & Penganalisis CV ATS]
Fase 1: Persiapan Lingkungan Kerja (Minggu 1)

Fase ini fokus pada penyiapan alat dan struktur dasar proyek.
- Langkah 1: Instalasi perangkat lunak pendukung (Node.js, Python 3.10+, Git).
- Langkah 2: Buat repositori Git (GitHub/GitLab) dengan dua folder utama: frontend-app dan backend-api.
- Langkah 3: Kumpulkan dataset awal. Cari 10-20 CV berformat PDF dan 5 deskripsi lowongan kerja untuk bahan uji coba nanti.

Fase 2: Pengembangan Backend (Mesin NLP & Scoring)
Kita mulai dari "otak" sistemnya terlebih dahulu menggunakan Python dan FastAPI.

- Langkah 1: Siapkan lingkungan Python (venv), lalu instal FastAPI, Uvicorn, spaCy, dan scikit-learn.
- Langkah 2: Buat skrip RegEx dan Rule-Based untuk mengekstrak data pasti (Email, Nomor HP, URL LinkedIn, jumlah kata).
- Langkah 3: Implementasikan spaCy untuk Named Entity Recognition (NER). Latih atau gunakan model bawaan untuk mendeteksi Nama, Organisasi, dan Keahlian (Skills).
- Langkah 4: Buat fungsi pembanding teks menggunakan TF-IDF / Cosine Similarity untuk membandingkan teks CV dengan deskripsi lowongan kerja.
- Langkah 5: Bungkus semua fungsi tersebut ke dalam Endpoint API (misal: POST /api/analyze) yang menerima input teks (JSON) dan mengembalikan skor serta umpan balik.

[Capstone 1: Kamu bisa mengirimkan teks mentah melalui Postman/cURL ke localhost FastAPI dan menerima respons JSON berupa metrik nilai dan daftar kelemahan CV.]()

Fase 3: Pengembangan Frontend & Ekstraksi PDF
Sekarang kita beralih ke wajah aplikasi dan proses membaca PDF di sisi klien.

- Langkah 1: Inisialisasi proyek web menggunakan Next.js (React) dan pasang TailwindCSS untuk styling.
- Langkah 2: Buat halaman unggah file. Integrasikan library pdf.js untuk membaca file PDF yang diunggah pengguna.
- Langkah 3: Tulis fungsi JavaScript yang akan mengambil teks dari pdf.js, mengemasnya menjadi JSON, lalu mengirimkannya (via Axios/Fetch) ke backend FastAPI-mu.
- Langkah 4: Buat komponen UI (diagram lingkaran atau progress bar) untuk menampilkan skor dan daftar umpan balik (Actionable Feedback) yang diterima dari backend.

[Capstone 2: Pengguna dapat mengunggah PDF di web, web mengekstrak teksnya secara real-time, mengirimnya ke API, dan menampilkan skor cantik di layar (Integrasi Frontend-Backend berhasil).]()

Fase 4: Fitur CV Builder (Pembuat CV)
Membangun fitur bagi pengguna yang skor CV-nya rendah dan ingin membuat CV baru.

- Langkah 1: Buat formulir (Form) dinamis di Next.js untuk mengisi Data Diri, Pengalaman, Pendidikan, dan Keahlian.
- Langkah 2: Buat 1 atau 2 template desain CV berbasis HTML/TailwindCSS yang bersih (format 1 kolom, font standar).
- Langkah 3: Hubungkan input formulir agar otomatis mengubah tampilan template CV secara real-time (live preview).
- Langkah 4: Integrasikan library cetak PDF di sisi klien, seperti react-to-print atau html2pdf.js, agar pengguna bisa mengunduh hasil CV-nya.

[Capstone 3: Pengguna dapat mengisi formulir, melihat preview CV-nya berubah secara langsung, dan mengunduhnya sebagai PDF berformat ATS-Friendly.]()

Fase 5: Pengujian Akhir (Testing & Refinement)

- Langkah 1: Uji sistem menggunakan CV dengan tata letak yang berantakan, CV dua kolom, dan CV berbahasa Indonesia maupun Inggris.
- Langkah 2: Sempurnakan pesan error. (Misal: jika PDF yang diunggah berupa gambar hasil scan, berikan peringatan bahwa sistem ATS tidak bisa membacanya).

Fase 6: Deployment (Rilis ke Internet)

- Langkah 1 (Frontend): Deploy aplikasi Next.js milikmu ke Vercel atau Netlify (Gratis, sangat cepat, dan dioptimalkan untuk Next.js).
- Langkah 2 (Backend): Deploy FastAPI-mu ke layanan cloud seperti Render, Railway, atau Koyeb. Pastikan layanannya memiliki RAM minimal 512MB - 1GB karena model NLP spaCy memakan cukup banyak memori saat berjalan.
- Langkah 3: Sambungkan URL API backend yang sudah live ke dalam variabel lingkungan (.env) di frontend.

[Capstone 4: Web bisa diakses oleh siapa saja melalui internet, berfungsi penuh dari analisis hingga pembuatan CV!]()

=== === === ===

⚠️ Catatan Kritis & Tantangan yang Akan Kamu Hadapi
Sebelum mulai menulis kode, simpan catatan ini karena ini adalah masalah yang pasti akan kamu temui:

Monster Bernama CORS (Cross-Origin Resource Sharing):
Karena frontend (Next.js) dan backend (FastAPI) berjalan di server/port yang berbeda, peramban (browser) akan memblokir komunikasi keduanya demi keamanan. 
Solusi: Kamu harus mengatur CORSMiddleware di file main.py FastAPI-mu dan mengizinkan URL frontend-mu.

PDF Hasil Scan / Gambar (Teks Tidak Bisa Diblok):
Sistem ATS asli dan pdf.js tidak menggunakan OCR (Pengenal Teks Optik). Jika CV dibuat dari Photoshop lalu disimpan sebagai JPG/PDF rata, tidak ada teks yang terbaca. Solusi: Buat logika pengecekan di Next.js: "Jika hasil ekstrak kata < 20 kata, munculkan pesan error bahwa PDF tidak memiliki format teks."

Privasi Data Pengguna (Etika Data):
CV mengandung informasi sangat sensitif (No KTP, Email, Alamat). Aturan Emas: Jangan pernah menyimpan (save() ke database) teks hasil ekstraksi di backend tanpa persetujuan eksplisit. Karena modelmu menggunakan FastAPI, proses teksnya di dalam memori RAM, kembalikan responsnya, dan biarkan data tersebut terhapus dengan sendirinya setelah direspons.

Umpan Balik Positif (UX/UI):
Saat frontend sedang menunggu FastAPI menghitung TF-IDF dan memproses NLP (bisa memakan waktu 2-5 detik), pastikan kamu membuat loading state (animasi loading) yang bagus agar pengguna tidak mengira web-nya rusak.
