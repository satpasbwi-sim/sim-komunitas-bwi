# Langkah yang Belum Dilaksanakan – SIM Komunitas

Dicatat 4 November 2026, diperbarui 31 Desember 2026. Centang `[x]` bila sudah selesai.
Semua langkah Apps Script dikerjakan dengan akun **satpasbwi@gmail.com** di https://script.google.com.

---

## A. Sebelum kegiatan UNIBA (Kamis 5 Nov) — selesai

- [x] **1. Kuota SIM Baru UNIBA = 20 di project "SIM Komunitas - Kuota Otomatis (v2, 2 Nov 2026)"**
  - Buka https://script.google.com/d/1s5wmRwgbqSlLGhELCJ6iHXz5l56N00Cgdxmc0l11LgRMx2aPW7tPwqzI/edit
  - Ctrl+F `Kamis 5 November 2026', tanggal: [2026, 11, 5]` → tambahkan sebelum `}` di akhir baris: `, kuota: { 'Baru': 20 }`
  - Simpan → jalankan **`pasang`** (bukan hanya `cekKuota`).
  - Alasan: v2 masih memakai kuota 50; portal sudah menampilkan 20. Tanpa langkah ini peserta ke-21 dst. tetap tercatat "Masuk kuota".
- [ ] **2. Pastikan hanya satu project kuota yang aktif**
  - Buka project **SIM Komunitas - Pemilahan & Kuota (v1)** → ⏰ Pemicu.
  - Bila ada `saatAdaPendaftar` / `cekKuotaBerkala` dan yang dipakai adalah v2 → hapus pemicu di v1.
- [x] **3. Saat hari H:** tampilkan sheet **Cetak SIM Baru / Cetak SIM Perpanjangan** lewat *Lihat → Sheet tersembunyi* bila sudah menjalankan `rapikanTab`.

## B. Setelah pendaftaran UNIBA ditutup

- [x] **4. Pasang Jadwal Layanan "satu klik"** (project *SIM Komunitas - API Portal Publik*)
  1. Ganti isi `Code.gs` dengan [`apps-script/PortalPublik.gs`](../apps-script/PortalPublik.gs) terbaru (sudah termasuk perbaikan nomor WhatsApp berawalan 0).
  2. **+ → Skrip** → `JadwalLayanan` → tempel [`apps-script/JadwalLayanan.gs`](../apps-script/JadwalLayanan.gs) → Simpan.
  3. Jalankan **`pasangJadwalLayanan`** → Izinkan.
  4. **Terapkan → Kelola deployment** → pilih deployment berakhiran `…WR_yA/exec` → ✏️ Edit → **Versi baru** → Terapkan.
  5. Cek: sheet **Jadwal Layanan** muncul (UNIBA 20/40) dan kolom kuning + kotak **Setujui ✔** muncul di **Usulan Lokasi**.
- [ ] **5. Rapikan tab spreadsheet** (bila belum): tambahkan [`apps-script/RapikanTab.gs`](../apps-script/RapikanTab.gs) ke project yang sama → jalankan **`rapikanTab`**. Batalkan dengan `tampilkanSemuaTab`.

- [ ] **5a. Dua versi portal:** setelah langkah 4, cek sheet **Jadwal Layanan** punya kolom **Layanan** (diisi otomatis "SIM Baru & Perpanjangan"), dan sheet **Usulan Lokasi** punya kolom **Layanan diusulkan** setelah usulan pertama dari portal. Bagikan link Versi B (`…/sim-komunitas-bwi/perpanjangan/`) ke koordinator wilayah yang hanya menginginkan perpanjangan.

## C. Setelah kegiatan UNIBA selesai (mulai Jumat 6 Nov)

- [ ] **6. Langkah 4 – project Kuota Otomatis (v2) membaca sheet "Jadwal Layanan"** *(kode siap 5 Nov 2026)*
  - ⚠️ **JANGAN dijalankan apa adanya.** Project v2 sudah diubah langsung pada 10–14 Nov (SMAN 1 Giri & SMK 17 Genteng, `tutup: true`, `PESAN_TUTUP`); menempel file ini akan menghapusnya. Gabungkan dulu dengan kode terbaru dari editor.
  - **Syarat:** langkah 4 bagian B (JadwalLayanan.gs + `pasangJadwalLayanan`) sudah dijalankan, sehingga sheet **Jadwal Layanan** ada.
  1. Buka project **SIM Komunitas - Kuota Otomatis (v2, 2 Nov 2026)**: https://script.google.com/d/1s5wmRwgbqSlLGhELCJ6iHXz5l56N00Cgdxmc0l11LgRMx2aPW7tPwqzI/edit
  2. Salin dulu isi `Kode.gs` yang lama ke dokumen cadangan (untuk berjaga-jaga).
  3. Ganti seluruh isi `Kode.gs` dengan [`apps-script/kuota-v2/Kode.gs`](https://github.com/satpasbwi-sim/sim-komunitas-bwi/blob/main/apps-script/kuota-v2/Kode.gs) → **Simpan**.
  4. Jalankan **`pasang`** sekali → Izinkan bila diminta. (Membangun ulang sheet SIM Baru/Perpanjangan dari jadwal di sheet, memasang ulang pemicu, dan menyimpan "sidik" jadwal.)
  5. Cek: Log menampilkan lokasi dari sheet; pilihan Google Form hanya berisi lokasi berstatus **Buka**.
  6. Pastikan pemicu `saatAdaPendaftar` / `cekKuotaBerkala` **tidak** aktif juga di project v1 (Pemilahan & Kuota).
  - Sesudahnya petugas cukup mengubah sheet **Jadwal Layanan** (Status, kuota, tanggal); dalam ±1 menit formulir & rumus kuota menyesuaikan. Tidak ada lokasi Buka → formulir tertutup sendiri; ada lagi → terbuka sendiri.
  - Lokasi "Perpanjangan saja": pendaftar SIM Baru di lokasi itu bertanda **"Tidak dilayani di lokasi ini"**; keterangan formulir menyebut lokasi itu khusus Perpanjangan.
  - Setelah `pasang`, jalankan lagi `rapikanTab` (project API Portal) bila ingin tab tertata.
- [ ] **7. Hapus data uji** baris usulan "tes" (U261104-001) di sheet **Usulan Lokasi**.
- [ ] **8. Arsipkan deployment lama** API Portal (`…AKfycbzQ6zt8…uwcl/exec`) lewat *Terapkan → Kelola deployment → Arsipkan* agar tidak tertukar.

## D. Tertunda lainnya

- [ ] **9. Deployment baru "SIM Komunitas - Kirim Bukti Ujian Teori"** (percepatan kiriman 1 Nov + batas hari & jam layanan 12 Nov; dicek 31 Des: **belum diterapkan**): *Terapkan → Kelola penerapan → ✏️ → Versi baru → Terapkan*. Pastikan pemicu `perbaruiRekapBerkala` (tiap 5 menit) ada di ⏰ Pemicu.
- [ ] **10. Periksa isi oleh petugas** sebelum disebarkan luas:
  - PDF **Ketentuan Peserta** (`unduhan/Ketentuan-Peserta-SIM-Komunitas-Banyuwangi.pdf`) – rujukan pasal Perpol 5/2021 jo. Perpol 2/2023 diambil dari Buku Digital, belum dicocokkan dengan naskah resmi.
  - **Kuis SIM A** di pop-up Latihan Ujian Praktik (disusun dari ketentuan Kep/105/VIII/2023 di Buku Digital).
  - Agar Claude bisa mencocokkan naskah resmi: tambahkan `peraturan.bpk.go.id` dan `sippn.menpan.go.id` di *Allowed domains* environment.
- [ ] **11. Gambar cover** masih bertuliskan "SATLANTAS POLRESTA BANYUWANGI" pada spanduk kartun. Kirim versi bertuliskan "Satpas" bila ingin diganti.
- [ ] **12. Uji tombol "📲 Pasang"** (PWA) di HP Android (Chrome) dan iPhone (Safari → Bagikan → Tambahkan ke Layar Utama).
- [ ] **13. (Opsional) Formulir pendaftaran langsung di portal** (Cara A): kirim *link isian otomatis* Google Form dan beri tahu apakah pertanyaan foto KTP wajib.
- [ ] **14. (Opsional) Inovasi berikutnya:** tiket QR pendaftar, info antrean hari H, angka capaian terbuka, daftar pengingat WhatsApp H-1.
- [x] **15. Tautkan portal dari Buku Digital**: tautan ada di B.12 (halaman B.19 sudah dihapus 11 Nov).

---

### Alamat penting
- **Portal Versi Lengkap:** https://satpasbwi-sim.github.io/sim-komunitas-bwi/
- **Portal Versi Perpanjangan:** https://satpasbwi-sim.github.io/sim-komunitas-bwi/perpanjangan/
- **Repo:** https://github.com/satpasbwi-sim/sim-komunitas-bwi
- **API Portal (dipakai):** https://script.google.com/macros/s/AKfycbzoHAKZwTeuKGKZldMFGv7_oPKrsh5x3MYk1weTZOOeBZZOQz5cuybgQ1bulJ8URWR_yA/exec
- **Spreadsheet:** https://docs.google.com/spreadsheets/d/1Gkn-UoX98ITUTdN2qMWVImjX_o7vxKCLS9xVibcEo0g/edit
- **Project kuota v2:** https://script.google.com/d/1s5wmRwgbqSlLGhELCJ6iHXz5l56N00Cgdxmc0l11LgRMx2aPW7tPwqzI/edit
