## 1.1 Purpose
Dokumen *Software Requirements Specification* (SRS) ini disusun untuk mendefinisikan spesifikasi kebutuhan perangkat lunak pada subsistem **Kanal Pembayaran Digital dan Settlement** (Kelompok 6 — Modul K4) di **Baitulmal Tazkia**. Dokumen ini bertujuan mendigitalisasi alur pencocokan donasi digital (kartu, QRIS, transfer bank, dompet elektronik) dan transfer langsung tanpa mengubah urutan proses, pelaksana, maupun aturan keputusan *as-is*, kecuali melalui prosedur *change control* yang disetujui.

**Sasaran pembaca dokumen ini meliputi:**
1. **PIC & Pemangku Kepentingan Baitulmal Tazkia:** Sebagai acuan validasi ruang lingkup sebelum tahap perancangan dan konstruksi (mengacu berita acara BMT-KKS-001 tanggal 12 November 2026).
2. **Tim Pengembang Kelompok 6 (Rishy, Maula, Putra, Nazril):** Sebagai rujukan tunggal dalam perancangan arsitektur berlapis (*controller-service-repository*), basis data mandiri, kontrak API, implementasi kode, dan pengujian.
3. **Dosen Pengampu & Tim Pendamping (MISI.302–MISI.305):** Sebagai artefak penilaian keterlacakan kebutuhan (*traceability*) dari hasil elisitasi hingga *deployment*.

## 1.2 Scope
Lingkup perangkat lunak ini ditetapkan berdasarkan pemodelan proses *as-is* dan batas sistem (*system boundary*) yang telah divalidasi bersama pemilik proses di Baitulmal Tazkia.

### 1.2.1 Task yang Didukung Aplikasi (Dalam Lingkup SRS)
* **Pengelolaan Tautan Pembayaran:** Pembuatan tautan pembayaran sekali bayar yang dapat dibagikan penggalang dana melalui situs penggalangan dana (`sahabatkebaikan.com`) maupun kanal digital lainnya, serta pemantauan capaiannya.
* **Penerimaan Callback Payment Gateway:** Pemrosesan notifikasi status pembayaran dari Payment Gateway Artivisi secara *idempotent* (menangani *callback* duplikat) disertai verifikasi tanda tangan (*signature verification*).
* **Impor Laporan Settlement:** Pengambilan laporan *settlement* harian dari Payment Gateway Artivisi (dana yang sudah disetorkan ke rekening lembaga beserta potongan biayanya) melalui API atau unggahan *file* dengan pencegahan impor ganda.
* **Rekonsiliasi Otomatis & Deteksi Selisih:** Pencocokan otomatis antara catatan donasi digital dan laporan *settlement*, serta penandaan selisih yang tidak tercocokkan untuk ditelusuri staf keuangan.
* **Rekonsiliasi Manual & Audit Trail:** Pencocokan manual oleh staf keuangan dengan pencatatan jejak audit (pelaku, data yang dicocokkan, dan waktu pencocokan).
* **Impor Mutasi Bank & Pencocokan Transfer Langsung:** Impor mutasi rekening bank Baitulmal Tazkia, pencocokan transfer langsung (yang buktinya dikirim donatur melalui WhatsApp) dengan mutasi rekening, dan pencatatannya sebagai donasi tervalidasi.

### 1.2.2 Task yang Tetap Manual (Di Luar Lingkup SRS)
* **Penyelesaian Sengketa/Refund Eksternal:** Pengajuan pengembalian dana (*refund*) atau eskalasi gangguan langsung ke pihak bank maupun Payment Gateway Artivisi di luar sistem.
* **Penelusuran Transfer Tanpa Berita di Luar Sistem:** Komunikasi langsung ke donatur apabila bukti transfer atau berita transfer tidak ditemukan sama sekali pada mutasi rekening.

*(Catatan: Kebutuhan yang mengubah urutan, pelaksana, atau aturan keputusan task pada model as-is tidak dimasukkan ke dalam SRS ini dan dicatat sebagai kandidat change request. Bagian yang belum memiliki kepastian dari pihak Baitulmal Tazkia ditandai sebagai Open Questions pada docs/08_oq_risiko_rencana.md).*
