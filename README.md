# Aturan kerja notebook NLP — Kelompok 03

**Setiap anggota dan AI yang membantunya hanya boleh mengedit sel milik anggota tersebut.** Sel lain boleh dibaca dan dijalankan untuk memahami alur eksperimen. Jangan menyimpan perubahan pada kode, narasi, output, atau metadata milik anggota lain.

[Notebook kelompok](KELOMPOK_3_TUBES_NLP.ipynb) menguji pengaruh threshold terhadap precision, recall, dan F1-score pada klasifikasi SMS spam. Pembagian tugas mengacu pada bagian I dari `TUBES NLP.docx`. Tabel berikut memetakan tugas tersebut ke 52 sel notebook, termasuk 18 sel kode dan 34 sel Markdown.

## Menjalankan notebook di Antigravity dan Colab

- **Antigravity/Jupyter** — Buka folder proyek yang berisi notebook dan `spam.csv`. Jalankan **Run All**. Sel 2 membaca file dari direktori kerja tanpa memerlukan internet.
- **Google Colab** — Unggah notebook `.ipynb` dan pilih **Run all**. Saat Sel 2 meminta unggahan, pilih `spam.csv` dari komputer. Jika file sudah ada di direktori kerja sesi Colab, Sel 2 langsung membacanya. Unggah kembali saat memulai sesi baru jika file belum tersedia.

Tidak perlu mengganti path atau mengedit kode saat berpindah lingkungan. Periksa keluaran Sel 2 dan 3 untuk memastikan ada 5.572 pesan, terdiri dari 4.825 ham dan 747 spam.

## Pembagian jobdesk dan batas edit

**Nomor sel hanya menghitung kode.** Sel 1 dimulai pada `import`. Lewati semua Markdown saat menghitung. Tanda — berarti tugas tersebut hanya mencakup Markdown.

| Jobdesk | Sel kode yang boleh diedit | Penanggung jawab |
| --- | --- | --- |
| Proposal, identitas, rumusan masalah, hipotesis, dan variabel | — | Sheila Stephanie Anindya |
| Setup, seed, pemuatan data, distribusi kelas, dan pembagian dataset | 1–4 | Sheila Stephanie Anindya |
| Pembersihan teks dan contoh hasil preprocessing | 5 | Sheila Stephanie Anindya |
| TF-IDF, pelatihan Logistic Regression, fungsi evaluasi, dan metrik baseline 0,5 | 6–7 | Muhammad Fachri Auravyano Saka |
| Penjelasan penggunaan probabilitas yang sama untuk seluruh kondisi | — | Muhammad Fachri Auravyano Saka |
| Evaluasi threshold 0,3 dan 0,7 | 8–9 | Rasyid Nafsyarie |
| Perbandingan metrik threshold 0,3, 0,5, dan 0,7 dalam satu tabel | 10 | Rasyid Nafsyarie |
| Pemeriksaan tambahan dan interpretasi hasil | 11–14 | Sinta Sintiani |
| Analisis kesalahan, confusion matrix, contoh dan kategori FP/FN | 15–18 | Sinta Sintiani |
| Kesimpulan, status hipotesis, keterbatasan, dan deklarasi kontribusi | — | Sinta Sintiani |

**Batas pekerjaan yang saling berkaitan**

- Fachri menghitung baseline 0,5 di Sel 7. Rasyid menggunakan hasil tersebut di Sel 10 bersama hasil 0,3 dan 0,7. Jika perhitungan baseline perlu diperbaiki, Fachri yang mengubah Sel 7.
- Sinta menangani validasi, uji ketahanan, bootstrap, dan kurva threshold di Sel 11–14 sesuai deklarasi notebook. DOCX hanya merinci tugas utama Sinta untuk analisis kesalahan, kesimpulan, dan keterbatasan.
- Setiap anggota melaporkan kontribusinya kepada Sinta. Sinta menyelaraskan deklarasi di akhir notebook dengan pekerjaan aktual tanpa persentase.

## Aturan untuk anggota dan asisten AI

1. **Tentukan siapa yang sedang dibantu.** Baca tabel pembagian tugas dan penanda sel kode sebelum mengedit. Jika nama anggota atau cakupan tugas belum jelas, tanyakan dahulu. Jika nomor dan nama pemilik tidak cocok dengan tabel, laporkan perbedaannya.
2. **Batasi perubahan pada sel yang diminta.** Pertahankan gaya kode, nama variabel, fungsi, format keluaran, dan urutan eksekusi yang sudah dipakai. Hindari menulis ulang seluruh notebook, mengganti metode, atau menambah dependensi hanya karena AI memilih pendekatan lain.
3. **Gunakan hasil dari sel sebelumnya.** Jangan menduplikasi fungsi, melatih model kedua, atau menimpa variabel milik anggota lain. Jika masalah berasal dari sel lain, laporkan nomor sel, pemilik, dan dampaknya. Serahkan perbaikan kepada pemiliknya.
4. **Pertahankan susunan notebook.** Jangan menyisipkan, memindahkan, memecah, atau menghapus sel dalam pekerjaan rutin. Jika kelompok menyepakati perubahan struktur, perbarui semua penanda yang bergeser, tabel README, dan deklarasi. Maksimal 80 sel.
5. **Periksa perubahan sebelum menyerahkan.** Jalankan pengujian di salinan kerja jika eksekusi mengubah output sel lain. Periksa diff dan simpan hanya perubahan yang diminta. Sampaikan nomor sel yang diubah, hasil pemeriksaan, dan dampak terhadap pekerjaan anggota berikutnya.

### Variabel yang dipakai bersama

| Dibuat di sel | Hasil yang harus tetap tersedia | Penggunaan berikutnya |
| --- | --- | --- |
| 1, 2, 4, 5 | `SEED`, `df`, `train`, `val`, `test` dengan kolom `text`, `y`, dan `clean` pada ketiga split | Fachri melatih model. Sinta memeriksa teks dan label. |
| 6–7 | `p_val`, `p_test`, `evaluate(y_true, proba, th)`, `baseline_test`, `baseline_val` | Rasyid dan Sinta mengevaluasi probabilitas dari model yang sama. |
| 8–10 | `res_03`, `res_07`, `hasil` | Rasyid mencocokkan tabel Markdown dengan keluaran Sel 10. Sinta memeriksa interpretasi dan kesimpulan. |
| 13, 16 | `y_t`, `pred`, `test_err`, `show_errors()` | Sinta membuat confusion matrix dan mengelompokkan kesalahan. |

### Contoh instruksi untuk AI

> Saya Rasyid Nafsyarie. Baca README.md dan periksa penanda sel kode. Perbaiki tampilan tabel di Sel 10 dan sesuaikan tabel Markdown tepat di bawahnya. Gunakan baseline_test, res_03, dan res_07 yang sudah ada. Hanya simpan perubahan pada kedua tabel tersebut. Jika masalah berasal dari sel lain, laporkan nomor sel dan pemiliknya.

## Penanda sel kode dan deklarasi kontribusi

**Hanya sel kode yang diberi komentar nomor dan nama penanggung jawab pada baris pertama.** Untuk sel Markdown, lihat pembagian tugas di tabel dan deklarasi kontribusi.

Gunakan komentar `# Sel 1 — Sheila Stephanie Anindya` pada sel impor pustaka dan lanjutkan hingga Sel 18. Abaikan angka eksekusi seperti `In [7]`. Menambah Markdown tidak menggeser nomor kode.

Dalam deklarasi kontribusi, kelompokkan pekerjaan menurut nama lengkap. Gunakan format `Sel 10 — Membuat tabel perbandingan metrik ketiga threshold` untuk kode dan `Markdown — Menyusun tabel ringkasan dari output Sel 10` untuk narasi.

## Ketentuan eksperimen

Ketentuan berikut mengikuti rancangan pada notebook saat ini. Perubahan rancangan harus dibahas bersama dan diikuti pembaruan kode, narasi, serta hasil yang terdampak.

- Dataset menggunakan `spam.csv`; label **spam = 1** dan **ham = 0**.
- Gunakan `SEED = 42` dan pembagian data stratified **70% train, 15% validation, 15% test**.
- Pertahankan preprocessing yang sama untuk seluruh kondisi eksperimen.
- TF-IDF hanya di-fit pada train. Validation dan test menggunakan transformasi dari TF-IDF tersebut.
- Gunakan TF-IDF parameter default dan Logistic Regression dengan `max_iter=1000`, `random_state=SEED`, serta parameter lain sesuai notebook.
- Dalam satu rangkaian eksperimen, model dilatih **satu kali**. Baseline 0,5 dan kondisi 0,3 serta 0,7 menggunakan probabilitas dari model yang sama.
- Aturan prediksi spam adalah `proba >= threshold`. Threshold 0,3; 0,5; dan 0,7 ditetapkan sejak awal. Jangan memilih threshold berdasarkan hasil test.
- Laporkan precision, recall, F1 kelas spam dan TP, FP, FN, TN. Kurva validation merupakan pemeriksaan tambahan sesuai rancangan notebook.
- Jangan menghapus duplikat atau mengganti dataset secara sepihak. Pertahankan pelaporan irisan teks train–test dan keterbatasannya.
- Untuk bootstrap, pertahankan 2.000 resampel berpasangan dan seed yang konsisten dengan notebook.

## Pemeriksaan sebelum pengumpulan

- [ ] Komentar setiap sel kode cocok dengan tabel dan deklarasi kontribusi. Deklarasi mencakup seluruh sel kode dan Markdown.
- [ ] Setiap anggota telah memeriksa kode, narasi, dan angka pada bagiannya.
- [ ] Saat integrasi akhir, jalankan ulang notebook dari sesi bersih dengan `spam.csv` tersedia. Gunakan **Restart Session → Run All** dan simpan output final.
- [ ] Metrik di tabel, grafik, interpretasi, dan kesimpulan cocok dengan output terbaru.
- [ ] Tautan Colab dapat diklik dan dibuka oleh penilai.
