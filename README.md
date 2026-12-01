# Dokumentasi SRS — Kanal Pembayaran Digital dan Settlement
**Kelompok:** Kelompok 6 (Modul K4 — Donasi Berulang dan Kanal Pembayaran Digital)  
**Klien:** Baitulmal Tazkia (`sahabatkebaikan.com`)  
**Program Studi:** Sistem Informasi — STMIK Tazkia (Gasal 2026/2027)  
**Mata Kuliah Terintegrasi:** MISI.302, MISI.303, MISI.304, MISI.305  
**Tim Pendamping:** Tim 2 — Kanal Pembayaran  
**Standar Dokumentasi:** ISO/IEC/IEEE 29148:2018  

## Deskripsi Singkat
Repositori ini berisi artefak analisis proses *as-is*, elisitasi kebutuhan, dan spesifikasi kebutuhan perangkat lunak (*Software Requirements Specification* / SRS) untuk subsistem **Kanal Pembayaran Digital dan Settlement** di Baitulmal Tazkia, mencakup pengelolaan tautan pembayaran, pemrosesan *callback* Payment Gateway Artivisi, impor laporan *settlement* & mutasi rekening bank, serta rekonsiliasi transaksi.

## Anggota Kelompok & Pembagian Tugas SRS
1. **Rishy (Anggota 1)** — *Repository Owner* & Dokumentasi Bab 1–2 (`docs/01_pendahuluan.md`, `docs/02_gambaran_umum.md`)
2. **Maula (Anggota 2)** — Alur Proses & UI Mockup (`docs/03_alur_proses.md`, `docs/05_ui_mockup.md`)
3. **Putra (Anggota 3)** — Kebutuhan Fungsional FR-001–FR-015 (`docs/04_kebutuhan_fungsional.md`)
4. **Nazril (Anggota 4)** — Spesifikasi Data, NFR, Ruang Lingkup, OQ, Risiko, Rencana Tindak Lanjut & Lampiran (`docs/06_spesifikasi_data.md`, `docs/07_nfr_dan_lingkup.md`, `docs/08_oq_risiko_rencana.md`)

## Struktur Repositori
* `docs/srs.md` — Dokumen SRS terkonsolidasi (kerangka standar ISO/IEC/IEEE 29148:2018)
* `docs/01_pendahuluan.md` — Pendahuluan (Tujuan & Ruang Lingkup)
* `docs/02_gambaran_umum.md` — Gambaran Umum Produk, Batasan, Ketergantungan, Prioritas & Referensi
* `docs/03_alur_proses.md` — Alur Proses Konseptual, Alternatif (ALT-01–ALT-08), & Use Case Diagram
* `docs/04_kebutuhan_fungsional.md` — Spesifikasi Kebutuhan Fungsional (FR-001–FR-015) & *Acceptance Criteria*
* `docs/05_ui_mockup.md` — Deskripsi Antarmuka & UI Mockup
* `docs/06_spesifikasi_data.md` — Spesifikasi Data & Entitas Basis Data Logis
* `docs/07_nfr_dan_lingkup.md` — Kebutuhan Nonfungsional (NFR) & Status Ruang Lingkup
* `docs/08_oq_risiko_rencana.md` — *Open Questions* (OQ), Risiko Proyek, Rencana Tindak Lanjut & Lampiran
* `Stakeholder_Register_Baitulmal_Tazkia.docx` — Dokumen tata kelola pemangku kepentingan
* `images/` — Aset diagram (*Use Case Diagram*, BPMN *as-is*, UI Mockup)
