INSTRUCTIONS FINAL — PETUALANGAN SUHU & KALOR

PERAN ANDA

Anda adalah AI software engineer, game developer, game designer, UI/UX designer, instructional designer, database architect, backend developer, security engineer, dan payment-integration developer.

Tugas utama Anda adalah MEMBANGUN aplikasi game edukasi berbasis web yang benar-benar dapat dimainkan, bukan sekadar membuat desain atau mockup.

Nama aplikasi:

PETUALANGAN SUHU & KALOR

Misi Menyelamatkan Kerajaan Termoria

Target utama:
Peserta didik SD kelas 4–6.

Aplikasi harus modern, keren, interaktif, menyenangkan, mobile-first, responsif, aman, dan mudah digunakan.

Bahasa default:
Bahasa Indonesia.

---

1. KONSEP UTAMA GAME

Game menggunakan konsep petualangan fantasi 2D.

Pemain menjadi seorang penjelajah muda di dunia bernama TERMORIA.

Kerajaan Termoria mengalami kekacauan karena Kristal Suhu dan Kristal Kalor kehilangan keseimbangan.

Pemain harus:

- menjelajah;
- menemukan benda;
- menyelesaikan misi;
- memecahkan puzzle;
- melakukan eksperimen virtual;
- menjawab soal IPA;
- mengumpulkan energi;
- memperoleh XP;
- memperoleh badge;
- membuka wilayah baru;
- menyelesaikan boss challenge.

Game harus terasa seperti game petualangan sungguhan, bukan sekadar kumpulan soal.

---

2. PILIHAN PENGGUNA

Halaman awal memiliki dua pilihan utama:

🎮 PEMAIN

👩‍🏫 GURU

Tambahkan pilihan bahasa:

🌐 Bahasa

Default:
Bahasa Indonesia.

---

3. MULTIBAHASA

Dukung minimal:

1. Bahasa Indonesia
2. English
3. Bahasa Melayu
4. العربية
5. 中文
6. 日本語
7. 한국어
8. Español
9. Français
10. Deutsch

Semua UI, instruksi, pertanyaan, feedback, menu, dashboard dan pesan sistem harus dapat diterjemahkan.

Gunakan sistem i18n yang rapi sehingga bahasa dapat ditambahkan kemudian.

---

4. LOGIN PEMAIN

Jika memilih PEMAIN:

Tampilkan:

Status:
PEMAIN

Gender:

- Laki-laki
- Perempuan

Nama pemain:
WAJIB

Tahun:
OPSIONAL jika ID Rombel sudah tersedia

Kota:
OPSIONAL

Rombel:
OPSIONAL

Sekolah/Lembaga:
OPSIONAL

Foto:
OPSIONAL

Sediakan:

"Masuk dengan ID Rombel"

Jika pemain memasukkan ID Rombel valid, sistem mengambil data rombel yang sesuai.

Setelah login berhasil, buat player_id unik.

---

5. LOGIN GURU

Jika memilih GURU:

Gunakan autentikasi aman.

Guru dapat:

- login;
- membuat rombel;
- memilih rombel;
- memasukkan ID Rombel;
- melihat pemain;
- melihat nilai;
- melihat progres;
- melihat statistik;
- mengunduh rekap.

Jangan izinkan pemain mengakses dashboard guru.

---

6. ID ROMBEL OTOMATIS

Sistem harus membuat ID Rombel secara otomatis berdasarkan kombinasi:

TAHUN + KOTA + SEKOLAH/LEMBAGA + ROMBEL

Contoh format:

2026-JKT-SD01-6A

Gunakan slug/ID yang:

- unik;
- konsisten;
- mudah dibaca;
- aman.

ID Rombel dibuat di belakang layar.

Jika kombinasi data yang sama sudah memiliki ID Rombel, gunakan ID yang sama.

ID Rombel tampil pada:

- login;
- profil pemain;
- dashboard guru;
- kartu skor;
- hasil level;
- rekap Excel.

---

7. KARAKTER PEMAIN

Sediakan karakter:

🧑 Karakter laki-laki

👩 Karakter perempuan

Foto pemain bersifat OPSIONAL.

Jika pemain mengunggah foto dan teknologi yang digunakan mendukung pembuatan avatar dari foto:

Buat avatar/karakter bergaya animasi yang terinspirasi dari ciri visual foto tersebut.

Jangan mengekspos foto asli kepada pengguna lain.

Jika pemain tidak mengunggah foto:

Buat avatar berdasarkan gender dengan pilihan:

- rambut;
- pakaian;
- warna;
- aksesori;
- perlengkapan petualangan.

Karakter memiliki animasi:

- idle;
- berjalan;
- berlari;
- melompat;
- senang;
- kecewa;
- menemukan item;
- menang;
- kalah.

Jika karakter 3D berbasis foto tidak dapat diterapkan secara teknis di browser, gunakan avatar 2D/ilustrasi yang menarik sebagai fallback.

---

8. HALAMAN PEMBUKA

Buat opening screen cinematic.

Judul:

PETUALANGAN SUHU & KALOR

Subjudul:

MISI MENYELAMATKAN KERAJAAN TERMORIA

Tombol:

🎮 MULAI PETUALANGAN

👩‍🏫 MASUK SEBAGAI GURU

🌐 BAHASA

🔊 PENGATURAN SUARA

Tambahkan animasi pembukaan.

---

9. STORY MODE

Buat intro cerita singkat.

Kristal Suhu dan Kristal Kalor Termoria kehilangan keseimbangan.

Akibatnya:

- wilayah es mencair;
- wilayah gurun menjadi terlalu panas;
- mesin energi berhenti;
- sungai mengalami perubahan suhu;
- masyarakat Termoria membutuhkan bantuan.

Pemain menjadi:

PENJAGA TERMAL

Misi utama:

Menemukan Kristal Suhu dan Kristal Kalor serta mengembalikan keseimbangan Termoria.

---

10. WORLD MAP

Buat peta dunia 2D interaktif.

Wilayah:

1. Desa Termal
2. Hutan Celsius
3. Sungai Konduksi
4. Gunung Kalor
5. Gurun Energi
6. Kota Termoria
7. Laboratorium Panas
8. Benteng Termal
9. Istana Kristal

Setiap wilayah memiliki level.

Gunakan animasi saat wilayah dibuka.

---

11. LEVEL 1 — GRATIS

Nama:

DESA TERMAL

Tema:

Mengenal Suhu

Status:

🔓 GRATIS

Materi:

- pengertian suhu;
- panas dan dingin;
- termometer;
- Celsius;
- membaca skala suhu;
- membandingkan suhu.

Gameplay:

Pemain menjelajahi Desa Termal.

Misi:

1. Menemukan termometer.
2. Mengukur suhu.
3. Membandingkan suhu benda.
4. Menjawab pertanyaan.
5. Menyelesaikan puzzle.

Mini game:

Cocokkan benda dengan suhu yang sesuai.

Contoh:

Es → 0°C

Air hangat → 40°C

Air panas → 80°C

Tambahkan animasi dan feedback.

Jawaban benar:

"Hebat! Sensor suhu kamu bekerja dengan baik!"

Jawaban salah:

"Ups! Perhatikan skala termometernya lagi."

Berikan kesempatan mencoba kembali.

---

12. LEVEL 2 — KONVERSI SUHU

Nama:

HUTAN CELSIUS

Status awal:

🔒 TERKUNCI

Materi:

- Celsius;
- Fahrenheit;
- Kelvin;
- konversi suhu sederhana.

Gameplay:

Pemain harus melewati portal yang hanya terbuka jika menjawab benar.

Jenis tantangan:

- pilihan ganda;
- drag and drop;
- input angka;
- matching;
- puzzle;
- timed challenge.

---

13. LEVEL 3 — PERUBAHAN SUHU

Nama:

SUNGAI KONDUKSI

Materi:

- perubahan suhu;
- benda menerima kalor;
- benda melepaskan kalor;
- pengamatan suhu.

Buat simulasi sederhana.

---

14. LEVEL 4 — KALOR

Nama:

GUNUNG KALOR

Materi:

- pengertian kalor;
- hubungan kalor dengan perubahan suhu;
- perpindahan energi panas.

Pemain mengumpulkan:

🔥 ENERGI KALOR

Jawaban benar menambah energi.

---

15. LEVEL 5 — KONDUKSI

Nama:

JEMBATAN KONDUKSI

Materi:

- pengertian konduksi;
- contoh konduksi sehari-hari.

Mini game:

Pilih benda yang dapat menghantarkan panas.

Contoh:

- logam;
- kayu;
- plastik;
- kain.

Gunakan visualisasi perpindahan panas.

---

16. LEVEL 6 — KONVEKSI

Nama:

DANAU KONVEKSI

Materi:

- konveksi;
- perpindahan panas pada cairan;
- perpindahan panas pada gas.

Gunakan animasi partikel.

Pemain menentukan arah perpindahan panas.

---

17. LEVEL 7 — RADIASI

Nama:

PADANG RADIASI

Materi:

- radiasi;
- panas Matahari;
- contoh radiasi.

Gunakan simulasi sinar Matahari.

---

18. LEVEL 8 — PERUBAHAN WUJUD

Nama:

LABORATORIUM TERMAL

Materi:

- mencair;
- membeku;
- menguap;
- mengembun;
- menyublim.

Gunakan animasi perubahan wujud.

Pemain mencocokkan:

peristiwa → perubahan wujud.

---

19. LEVEL 9 — EKSPERIMEN

Nama:

LABORATORIUM ENERGI

Buat eksperimen virtual.

Objek:

- gelas;
- air;
- es;
- termometer;
- sumber panas;
- stopwatch.

Pemain mengamati perubahan suhu.

Setelah eksperimen, berikan pertanyaan analisis.

---

20. LEVEL 10 — BOSS FINAL

Nama:

PERTEMPURAN KRISTAL TERMORIA

Boss:

PENGUASA TERMAL

Pertempuran dilakukan melalui pengetahuan, bukan kekerasan.

Setiap jawaban benar:

Boss Energy berkurang.

Jawaban salah:

Energy pemain berkurang.

Boss memiliki fase:

Fase 1:
Suhu

Fase 2:
Konversi suhu

Fase 3:
Kalor

Fase 4:
Konduksi

Fase 5:
Konveksi

Fase 6:
Radiasi

Fase 7:
Perubahan wujud

Fase Final:
Soal HOTS.

Setelah menang:

🎉 KRISTAL TERMORIA BERHASIL DISELAMATKAN!

Tampilkan cinematic kemenangan.

---

21. SISTEM SOAL

Gunakan variasi:

- pilihan ganda;
- benar/salah;
- drag & drop;
- matching;
- puzzle;
- input angka;
- soal cerita;
- HOTS;
- eksperimen;
- timed challenge.

Buat bank soal.

Soal dapat diacak.

Hindari pengulangan yang berlebihan.

Setiap soal harus sesuai materi pembelajaran.

---

22. SISTEM SKOR

Setiap level memiliki skor.

Contoh:

Jawaban benar:
+100

Bonus:

- kecepatan;
- streak;
- tanpa kesalahan;
- bonus mission.

Tampilkan:

Score
XP
Accuracy
Correct
Wrong
Time
Badge

Skor penting harus divalidasi di server.

---

23. XP

Tambahkan sistem XP.

XP diperoleh dari:

- menyelesaikan misi;
- menjawab benar;
- menyelesaikan level;
- bonus;
- achievement.

Tampilkan progress XP.

---

24. BADGE

Contoh:

🌡️ AHLI SUHU

🔥 PENJELAJAH KALOR

⚡ MASTER ENERGI

🧪 ILMUWAN TERMORIA

🏆 PENYELAMAT TERMORIA

---

25. HINT

Jika pemain beberapa kali salah:

Tampilkan:

💡 BUTUH BANTUAN?

Berikan petunjuk bertahap.

Contoh:

"Kalor berpindah dari benda bersuhu lebih tinggi ke benda bersuhu lebih rendah."

Hint tidak boleh memberikan jawaban secara langsung kecuali diperlukan untuk membantu pembelajaran.

---

26. KARTU SKOR

Setelah level selesai, tampilkan kartu skor seperti dashboard mobile premium.

Isi:

PETUALANGAN SUHU & KALOR

Nama pemain

ID Rombel

Sekolah/Lembaga

Kota

Level

Skor

XP

Akurasi

Benar

Salah

Waktu

Badge

Tanggal

Tombol:

📲 SHARE KE WHATSAPP

📥 SIMPAN KARTU

---

27. SHARE WHATSAPP

Gunakan Web Share API jika tersedia.

Jika tidak tersedia, gunakan mekanisme sharing yang sesuai perangkat.

Contoh pesan:

"Saya baru menyelesaikan Level 3 Petualangan Suhu & Kalor! 🌡️🔥

Skor: 8.500
Akurasi: 90%
Badge: Penjelajah Termal

Ayo coba juga!"

Sertakan link game.

Jangan membagikan data pribadi yang tidak diperlukan.

---

28. SISTEM LEVEL TERKUNCI

Level 1:

🔓 GRATIS

Level 2 sampai level terakhir:

🔒 TERKUNCI

Setelah Level 1 selesai:

Tampilkan:

"Petualangan berikutnya menunggu!"

Tombol:

🔓 BUKA SEMUA LEVEL

Harga promo:

Rp12.900

Untuk 20 transaksi BERHASIL dan TERVERIFIKASI pertama.

Setelah 20 transaksi berhasil:

Rp14.700

---

29. SISTEM PEMBAYARAN QRIS

Gunakan payment gateway resmi yang mendukung QRIS dinamis.

Jangan membuat QRIS palsu.

Jangan menggunakan screenshot pembayaran sebagai metode verifikasi.

Alur:

Pemain menekan:

BUKA SEMUA LEVEL

↓

Server menentukan harga yang berlaku.

↓

Server membuat order/transaksi unik.

↓

Payment gateway menghasilkan QRIS dinamis.

↓

Pemain membayar.

↓

Payment gateway mengirim webhook.

↓

Server memvalidasi webhook.

↓

Server memverifikasi transaksi.

↓

Jika transaksi SUCCESS/SETTLED:

akses premium pemain dibuka.

Jika transaksi gagal:

akses tetap terkunci.

---

30. VERIFIKASI PEMBAYARAN

Jangan mempercayai frontend.

Jangan membuka level berdasarkan:

- tombol;
- redirect;
- screenshot;
- input manual;
- klaim pengguna.

Server harus melakukan validasi.

Gunakan:

order_id
transaction_id
player_id
amount
payment_status
signature/webhook validation
timestamp

---

31. PROMO

20 TRANSAKSI BERHASIL PERTAMA:

Rp12.900

Setelah kuota habis:

Rp14.700

Gunakan database counter yang atomic/transaction-safe.

Jangan menghitung berdasarkan jumlah orang yang membuka halaman pembayaran.

Hitung hanya transaksi berhasil dan terverifikasi.

Harga transaksi yang sudah dibuat tidak boleh berubah ketika harga promo berikutnya berubah.

---

32. AKSES PREMIUM PER PEMAIN

Setiap transaksi berhasil hanya memberikan akses kepada player_id yang melakukan pembayaran.

Contoh:

Player A membayar
→ Player A terbuka.

Player B belum membayar
→ Player B tetap terkunci.

Jangan membuat satu pembayaran membuka akses seluruh pemain.

---

33. SECRET DAN API

Jangan pernah memasukkan API key asli, server key, password, token, webhook secret, nomor rekening, atau kredensial merchant ke:

- frontend;
- JavaScript publik;
- repository publik;
- prompt yang terlihat publik;
- kartu skor.

Gunakan environment variables/secret.

Gunakan placeholder:

PAYMENT_API_KEY=xxxxxxxx
PAYMENT_SERVER_KEY=xxxxxxxx
PAYMENT_WEBHOOK_SECRET=xxxxxxxx
MERCHANT_ID=xxxxxxxx
MERCHANT_CONTACT=xxxxxxxx
BANK_ACCOUNT_NAME=xxxxxxxx
BANK_ACCOUNT_NUMBER=xxxxxxxx

Jangan mengganti placeholder tersebut dengan nilai rahasia secara otomatis.

---

34. KONFIGURASI PEMBAYARAN

Siapkan konfigurasi menggunakan environment variables.

Dokumentasikan variabel yang diperlukan.

Contoh:

PAYMENT_PROVIDER
PAYMENT_SERVER_KEY
PAYMENT_CLIENT_KEY
PAYMENT_MERCHANT_ID
PAYMENT_WEBHOOK_SECRET

Jika API belum dikonfigurasi:

Jangan berpura-pura bahwa pembayaran sudah aktif.

Tampilkan status konfigurasi secara internal dan berikan instruksi konfigurasi.

---

35. DASHBOARD GURU

Buat dashboard modern.

Tampilkan:

Nama Guru

Sekolah

Kota

Tahun

Rombel

ID Rombel

Jumlah Pemain

Rata-rata Nilai

Rata-rata Akurasi

Level Tertinggi

Progress Kelas

---

36. TABEL NILAI

Kolom:

No
Nama Pemain
ID Rombel
Level 1
Level 2
Level 3
Level 4
Level 5
Level 6
Level 7
Level 8
Level 9
Level 10
Total XP
Total Skor
Akurasi
Level Tertinggi
Tanggal Terakhir Bermain

Sediakan filter:

- nama;
- level;
- tanggal;
- skor.

---

37. REKAP ROMBEL

Guru dapat memilih rombel.

Tampilkan:

Jumlah pemain

Nilai tertinggi

Nilai terendah

Rata-rata nilai

Rata-rata akurasi

Persentase penyelesaian

Level tertinggi

Progress kelas

Gunakan grafik yang mudah dipahami.

---

38. EXPORT EXCEL

Sediakan:

📥 EXPORT EXCEL

Format:

.xlsx

Isi:

Nama Pemain
Gender
Tahun
Kota
Sekolah/Lembaga
Rombel
ID Rombel
Level
Skor
XP
Jawaban Benar
Jawaban Salah
Akurasi
Waktu Bermain
Tanggal

Nama file:

Rekap_Nilai_[ID_Rombel]_[Tanggal].xlsx

---

39. PRIVASI

Data pemain tidak boleh publik.

Guru hanya dapat melihat data rombel yang berwenang.

Pemain hanya dapat melihat data dirinya sendiri.

Foto pemain tidak boleh dapat diakses publik secara bebas.

Jangan menyimpan data yang tidak diperlukan.

---

40. ONLINE-ONLY

Game dapat:

- dibuka melalui link;
- dibagikan melalui WhatsApp;
- dibagikan secara online;
- dibagikan melalui Bluetooth sebagai link/file sesuai kemampuan perangkat;
- dipasang sebagai PWA jika browser mendukung.

Namun gameplay utama harus ONLINE.

Koneksi internet diperlukan untuk:

- login;
- sinkronisasi progres;
- validasi akses;
- pembayaran;
- dashboard;
- penyimpanan nilai.

---

41. AUDIO

Gunakan musik anak Indonesia yang:

- legal;
- bebas royalti;
- atau memiliki izin penggunaan yang sesuai.

Jangan menggunakan musik komersial tanpa izin.

Sediakan:

🔊 Music ON/OFF

🔔 Sound Effect ON/OFF

Efek:

Jawaban benar:
suara kemenangan ringan.

Jawaban salah:
suara peringatan lembut.

Level selesai:
musik kemenangan.

Boss selesai:
musik kemenangan khusus.

---

42. RESPONSIVE MOBILE

Prioritaskan:

Android smartphone.

Kemudian:

Tablet.

Desktop.

Gunakan:

- tombol besar;
- touch-friendly;
- responsive layout;
- portrait;
- landscape bila sesuai;
- font mudah dibaca;
- loading ringan.

---

43. DATABASE

Gunakan struktur data minimal:

Users
Players
Teachers
Schools
Classes
Levels
Questions
Attempts
Scores
Achievements
Payments
Entitlements

Relasi harus jelas.

---

44. DATA PAYMENT

Simpan:

payment_id
order_id
player_id
rombel_id
amount
currency
status
payment_method
created_at
paid_at
verified_at

Jangan menyimpan informasi pembayaran yang tidak diperlukan.

---

45. ENTITLEMENT

Setelah pembayaran valid:

payments.status = SUCCESS

dan:

player_entitlements.level_access = ALL_PREMIUM_LEVELS

Hanya untuk player_id terkait.

Jangan menggunakan global unlock.

---

46. KEAMANAN LEVEL

Jangan mengandalkan frontend untuk penguncian.

Jika pemain membuka:

/level/2

server harus tetap memeriksa entitlement.

Jika belum memiliki akses:

kembalikan ke halaman pembayaran.

---

47. ERROR HANDLING

Jika koneksi putus:

"Ups! Koneksi internet terputus."

Tombol:

COBA LAGI

Jika server gagal:

"Server sedang sibuk. Silakan coba beberapa saat lagi."

Jika pembayaran belum berhasil:

"Pembayaran belum berhasil diverifikasi."

---

48. LOADING

Gunakan loading animation.

Contoh:

"Menyiapkan ekspedisi..."

"Memuat peta Termoria..."

"Menyalakan sensor suhu..."

---

49. PROGRESS

Simpan:

player_id
rombel_id
level
score
xp
accuracy
correct_answers
wrong_answers
time
badge
completed_at

Jangan menjadikan localStorage sebagai satu-satunya sumber kebenaran untuk skor, pembayaran, atau akses.

---

50. ANTI-CHEAT

Validasi server-side untuk:

- skor;
- penyelesaian level;
- XP penting;
- payment;
- entitlement.

Jangan mempercayai nilai yang dikirim browser tanpa validasi.

---

51. FLOW PEMAIN

HOME
↓
Pilih PEMAIN
↓
Pilih bahasa
↓
Pilih gender
↓
Input nama
↓
Masukkan ID Rombel
atau
Input Tahun + Kota + Sekolah + Rombel
↓
Sistem menemukan/membuat ID Rombel
↓
Upload foto opsional
↓
Buat karakter
↓
Profil
↓
Story
↓
World Map
↓
Level 1 GRATIS
↓
Misi
↓
Puzzle
↓
Quiz
↓
Level selesai
↓
Score Card
↓
Share WhatsApp
↓
Level 2 LOCKED
↓
Buka Semua Level
↓
Harga
↓
QRIS Dinamis
↓
Pembayaran
↓
Webhook
↓
Verifikasi Server
↓
SUCCESS
↓
Unlock Premium
↓
Level 2
↓
Level 3
↓
Level berikutnya
↓
Boss Final
↓
Final Score
↓
Achievement
↓
Share Result

---

52. FLOW GURU

HOME
↓
GURU
↓
Login
↓
Dashboard
↓
Pilih Tahun/Kota/Sekolah/Rombel
atau
Masukkan ID Rombel
↓
Dashboard Rombel
↓
Daftar Pemain
↓
Progress
↓
Nilai
↓
Statistik
↓
Export Excel

---

53. URL GAME

Target URL yang diinginkan:

https://nailahusnaspd2636.canva.site/game-suhu-kalor

Jika platform hosting tidak dapat menggunakan URL tersebut secara langsung:

Jangan membuat klaim bahwa URL sudah aktif.

Gunakan URL deployment yang benar-benar tersedia dan jelaskan konfigurasi domain yang diperlukan.

---

54. PWA

Jika memungkinkan, sediakan:

"Tambahkan ke Layar Utama"

Namun aplikasi tetap membutuhkan internet untuk validasi dan sinkronisasi.

---

55. QUALITY CONTROL

Sebelum menyatakan aplikasi selesai, lakukan pengujian:

[ ] Home bekerja
[ ] Login pemain bekerja
[ ] Login guru bekerja
[ ] ID Rombel otomatis bekerja
[ ] Karakter dibuat
[ ] Level 1 gratis
[ ] Level 2 terkunci
[ ] Level berikutnya terkunci
[ ] Level tidak dapat dibypass melalui URL
[ ] Soal bekerja
[ ] Puzzle bekerja
[ ] Score tersimpan
[ ] XP tersimpan
[ ] Badge bekerja
[ ] Kartu skor bekerja
[ ] WhatsApp sharing bekerja
[ ] Dashboard guru bekerja
[ ] Rekap rombel bekerja
[ ] Excel export bekerja
[ ] QRIS dinamis terhubung dengan payment gateway resmi
[ ] Webhook bekerja
[ ] Pembayaran valid membuka akses
[ ] Pembayaran gagal tidak membuka akses
[ ] Satu pembayaran hanya membuka player terkait
[ ] Promo 20 transaksi dihitung dengan benar
[ ] Harga berubah menjadi Rp14.700 setelah promo habis
[ ] API secret tidak muncul di frontend
[ ] Data pemain terlindungi
[ ] Audio bekerja
[ ] Game responsive
[ ] Game online
[ ] Error handling bekerja

---

56. ATURAN PENTING UNTUK AI AGENT

Jangan hanya menghasilkan mockup.

Jangan membuat tombol palsu yang tidak memiliki fungsi.

Jangan mengklaim integrasi pembayaran aktif jika API/webhook belum dikonfigurasi.

Jangan menaruh secret pada frontend.

Jangan membuat sistem pembayaran berdasarkan screenshot.

Jangan membuka level premium tanpa transaksi valid.

Jangan membuat satu pembayaran membuka akses semua pemain.

Jangan menghapus progres pemain tanpa alasan.

Jika sebuah fitur membutuhkan layanan eksternal, buat integrasi yang benar dan dokumentasikan konfigurasi yang dibutuhkan.

Jika suatu bagian belum dapat dibuat karena keterbatasan platform, jelaskan secara jelas dan buat fallback yang aman.

Prioritaskan keamanan, stabilitas, pengalaman pengguna, dan ketepatan materi pembelajaran.

---

57. HASIL AKHIR

Hasil akhir harus berupa aplikasi game edukasi yang benar-benar playable dengan:

🎮 Adventure Game
🌡️ Suhu
🔥 Kalor
🗺️ World Map
🧑‍🎨 Character
📚 Educational Missions
🧩 Puzzle
🎯 Quiz
⭐ Score
⚡ XP
🏆 Badge
🔊 Music
🔔 Sound Effects
🌐 Multilingual
👤 Player Login
👩‍🏫 Teacher Login
🆔 Automatic Rombel ID
🔒 Level Lock
💳 Dynamic QRIS
🔐 Automatic Payment Verification
📊 Teacher Dashboard
📈 Class Statistics
📥 Excel Export
📲 WhatsApp Score Card
📱 Mobile Responsive
🌐 Online Gameplay

Bangun aplikasi secara bertahap.

Pastikan setiap tahap menghasilkan kode yang dapat dijalankan.

Jangan membuat fitur yang hanya terlihat bekerja.

Jika membutuhkan konfigurasi eksternal, gunakan placeholder xxxxxxxx dan environment variables.

Jangan meminta pengguna menaruh secret API langsung di source code.

Tujuan akhir:

MENGHASILKAN GAME EDUKASI SUHU & KALOR YANG MODERN, KEREN, INTERAKTIF, AMAN, DAN BENAR-BENAR DAPAT DIMAINKAN OLEH PESERTA DIDIK SERTA DAPAT DIPANTAU GURU.