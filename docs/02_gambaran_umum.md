**1.3 Product perspective**

Subsistem **Kanal Pembayaran Digital dan Settlement** (Kelompok 6 — Modul K4) merupakan satu subsistem utuh dengan *database*, aplikasi, dan jalur *deployment* mandiri dalam ekosistem sistem informasi terintegrasi Baitulmal Tazkia.

* **Model Proses As-Is & Batas Sistem:** Merujuk pada dokumen alur kerja (`docs/Alur Kerja Rekonsiliasi dan Settlement.docx`), diagram alur (`images/diagram_mermaid.png`), serta file model BPMN 2.0 proses *as-is* yang telah divalidasi pemilik proses.

**Posisi dalam Peta Ketergantungan Antarkelompok**

Berdasarkan matriks ketergantungan pada *workbook* proyek, interaksi subsistem ini dengan pihak hulu, hilir, dan eksternal adalah sebagai berikut:

| Arah | Pihak Terkait | Jenis | Peran & Pertukaran Data |
| :--- | :--- | :--- | :--- |
| **Hulu** | **Penerimaan Donasi** | Kontrak kelompok | Menerima donasi dari tautan pembayaran dan menyediakan catatan donasi sebagai sisi pembukuan yang dicocokkan dengan laporan *settlement*. |
| **Hulu** | **Payment Gateway Artivisi** | Produk eksternal | Menyediakan layanan tautan pembayaran, *callback* status pembayaran, dan laporan *settlement* harian. |
| **Hilir** | **Laporan Penghimpunan dan Tutup Periode** | Kontrak kelompok | Mengambil status pencocokan per donasi digital (termasuk transfer langsung ke rekening) untuk membedakan dana yang sudah masuk rekening dari dana yang masih dalam proses *settlement*. |
| **Hilir** | **Serah Terima dan Setoran Kas Booth** | Kontrak kelompok | Mengambil baris mutasi rekening yang berupa setoran tunai sebagai pasangan pencocokan bukti setor. |

**1.4 Product functions**

Ringkasan fungsi utama yang disediakan oleh subsistem ini merujuk langsung pada *Use Case Diagram* (`images/usecase.jpeg`) dan rincian kebutuhan fungsional (`FR-001` hingga `FR-015` pada `docs/04_kebutuhan_fungsional.md`):
1. **Manajemen Tautan Pembayaran Program:** Membuat tautan pembayaran sekali bayar yang dapat dibagikan penggalang dana dan memantau capaian donasinya.
2. **Pemrosesan Callback Payment Gateway:** Menerima dan memvalidasi notifikasi status transaksi secara *idempotent* beserta verifikasi tanda tangan dari Artivisi.
3. **Impor Laporan Settlement & Mutasi Bank:** Mengambil data transaksi harian dan potongan biaya dari Artivisi serta mutasi rekening bank Baitulmal Tazkia tanpa duplikasi.
4. **Rekonsiliasi Otomatis & Manajemen Selisih:** Mencocokkan catatan donasi digital dengan laporan *settlement* serta menandai selisih untuk ditelusuri.
5. **Rekonsiliasi Manual & Pencatatan Audit:** Memfasilitasi pencocokan manual oleh staf keuangan (termasuk transfer langsung via WhatsApp) lengkap dengan jejak audit (*audit trail*).

**1.5 User characteristics**

Peran pengguna di bawah ini disusun berdasarkan pemetaan *lane* pada model BPMN *as-is* dan dokumen `Stakeholder_Register_Baitulmal_Tazkia.docx`:

| Peran Pengguna (*Lane* BPMN) | Deskripsi Tugas & Interaksi dengan Sistem | Tingkat Kemahiran Teknis |
| :--- | :--- | :--- |
| **Staf Keuangan** | Mengimpor laporan *settlement* dan mutasi bank, menelusuri daftar selisih, serta melakukan pencocokan manual. | Menengah (terbiasa menggunakan *spreadsheet* dan perbankan daring). |
| **Penggalang Dana / Admin Program** | Membuat tautan pembayaran per program dan memantau capaian penghimpunan digital. | Menengah (terbiasa menggunakan aplikasi web operasional). |
| **Donatur** *(Aktor Eksternal)* | Melakukan pembayaran melalui tautan kanal digital atau transfer langsung ke rekening Baitulmal Tazkia. | Beragam (pengguna umum ponsel pintar/peramban web). |

**1.6 Limitations**

Pengembangan dan pengoperasian subsistem ini terikat pada batasan-batasan berikut:
1. **Pelindungan Data Pribadi:** Seluruh pengelolaan data pribadi donatur maupun penerima manfaat wajib mematuhi **Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP)**, dengan autentikasi staf melalui OpenID Connect (akun Google), kontrol akses berbasis peran, serta verifikasi OTP berbasis TOTP jika memuat data pribadi spesifik.
2. **Penggunaan Data Sintetis & Keamanan Kredensial:** Selama fase pengembangan hingga perjanjian pemrosesan data resmi ditandatangani, tim pengembang menggunakan data contoh/sintetis dan dilarang menyimpan kredensial, *client secret*, maupun *signing key* di dalam kode repositori.
3. **Integrasi Antarsubsistem Hanya Melalui API:** Kelompok hilir hanya mengakses data melalui kontrak API yang disepakati; tidak diperbolehkan adanya *foreign key* lintas *database* yang merujuk tabel milik subsistem lain.

**1.7 Assumptions and dependencies**

**1.7.1 Asumsi**
* Koneksi internet pada lingkungan operasional Baitulmal Tazkia memadai untuk mengakses antarmuka web responsif (termasuk pada lebar layar ponsel petugas lapangan) dan menerima *callback* secara waktu nyata.
* Tanggal *cutover* (peralihan ke sistem baru) ditetapkan sesuai jadwal perkuliahan Minggu ke-3 / gelombang *cutover*.

**1.7.2 Ketergantungan & Rencana Mitigasi**

| Pihak / Subsistem Terkait | Bentuk Ketergantungan | Rencana Tindakan / Mitigasi Jika Tidak Terpenuhi |
| :--- | :--- | :--- |
| **Kelompok Penerimaan Donasi (Hulu)** | Penyediaan catatan donasi sebagai sisi pembukuan yang dicocokkan dengan laporan *settlement*. | Menggunakan data contoh/sintetis sesuai kontrak API selama fase awal hingga layanan kelompok hulu siap terintegrasi. |
| **Kelompok Laporan Penghimpunan & Kas Booth (Hilir)** | Kesiapan konsumsi *endpoint* API status pencocokan donasi dan baris mutasi setoran tunai. | Menyediakan spesifikasi OpenAPI versi 1.0/1.1 dan *mock response* agar pengembangan kelompok hilir tidak terhambat. |
| **Payment Gateway Artivisi** | Pengiriman *callback* bertanda tangan dan laporan *settlement* harian. | Menyediakan fitur unggah manual file laporan *settlement* sebagai cadangan jika koneksi API mengalami gangguan. |

**1.8 Apportioning of requirements**

Penentuan prioritas kebutuhan pada dokumen ini menggunakan metode **MoSCoW** (*Must have, Should have, Could have, Won't have*) yang ditetapkan berdasarkan hasil elisitasi dan dampak penyelesaian masalah pencocokan manual *as-is*:
* **Must have:** Seluruh kebutuhan inti yang menopang *task* pada lingkup proyek (tautan pembayaran, *callback* idempoten dengan verifikasi tanda tangan, impor *settlement*/mutasi anti-duplikat, dan rekonsiliasi otomatis/manual beserta jejak audit).
* **Should have:** Kebutuhan pendukung efisiensi penelusuran selisih yang tidak menghambat alur utama jika tertunda.
* **Could have:** Peningkatan kenyamanan antarmuka tambahan selama tidak mengubah aturan bisnis.
* **Won't have:** Kebutuhan di luar batas sistem atau kebutuhan yang mengubah urutan, pelaksana, maupun aturan keputusan proses *as-is* (dicatat sebagai kandidat *change request*).

**2 References**

1. **Berita Acara Konfirmasi Kebutuhan Sistem BMT-KKS-001** — Konfirmasi kebutuhan 6 modul Baitulmal Tazkia tertanggal 12 November 2026.
2. **Workbook Proyek Kelompok 6 (Modul K4)** — *Kanal Pembayaran Digital dan Settlement*, Program Studi Sistem Informasi STMIK Tazkia, Gasal 2026/2027.
3. **Catatan Wawancara PIC & Hasil Survei Baitulmal Tazkia** — Sesi elisitasi dan observasi proses *as-is* Minggu ke-2 dan Minggu ke-3.
4. **Stakeholder Register Baitulmal Tazkia** — `Stakeholder_Register_Baitulmal_Tazkia.docx` pada *root repository*.
5. **ISO/IEC/IEEE 29148:2018** — *Systems and software engineering — Life cycle processes — Requirements engineering* (Subklausul 8.5.2 & Klausul 9.6).
