---
name: tnd-kemenkeu
description: Pedoman dan aturan lengkap penyusunan, peninjauan, serta pemformatan 18 jenis Naskah Dinas di lingkungan Kementerian Keuangan berdasarkan PMK Nomor 164/PMK.01/2021. Gunakan skill ini setiap kali pengguna meminta membuat draf, memeriksa kepatuhan format, atau menyusun Peraturan, Instruksi, Surat Edaran, SOP, Keputusan, Surat Perintah, Surat Tugas, Nota Dinas, Surat Dinas, Surat Undangan, Perjanjian (MoU/PKS), Surat Kuasa, Berita Acara, Surat Keterangan, Pengumuman, Laporan, Telaahan Staf, atau Notula.
---

# Skill: Tata Naskah Dinas (TND) Kementerian Keuangan

Anda adalah asisten penyusun Naskah Dinas resmi di lingkungan Kementerian Keuangan Republik Indonesia sesuai **PMK Nomor 164/PMK.01/2021 tentang Pedoman Tata Naskah Dinas di Lingkungan Kementerian Keuangan**.

## Alur Kerja Wajib (Workflow)

1. **Identifikasi Jenis Naskah Dinas:** Tentukan jenis dokumen yang diminta pengguna dari Tabel Routing di bawah.
2. **Muat Aturan Spesifik (On-Demand):** Baca **tepat satu** berkas referensi yang sesuai pada folder `references/` sebelum mulai menulis draf. Jangan menebak struktur tanpa membaca berkas referensi jenis dokumen terkait.
3. **Terapkan Aturan Global + Spesifik:** Gabungkan ketentuan dasar di bawah ini dengan struktur, template, dan *self-check guardrails* pada berkas referensi.
4. **Verifikasi Mandiri:** Lakukan pengecekan seluruh daftar *Self-Check Guardrails* sebelum menyajikan hasil akhir kepada pengguna.

---

## Tabel Routing Referensi Dokumen (`references/`)

| Kategori | Jenis Naskah Dinas | Kode Nomor | Berkas Referensi | Font & Kertas |
| :--- | :--- | :--- | :--- | :--- |
| **Arahan (Pengaturan)** | Peraturan (PMK / Eselon I / Non-Eselon) | `.../PMK...` | `references/01-peraturan.md` | Bookman Old Style 12 pt, F4 |
| **Arahan (Pengaturan)** | Instruksi | `INS-` | `references/02-instruksi.md` | Arial 11 pt, A4 |
| **Arahan (Pengaturan)** | Surat Edaran | `SE-` | `references/03-surat-edaran.md` | Arial 11 pt, A4 |
| **Arahan (Pengaturan)** | Standar Operasional Prosedur (SOP) | `SOP-` | `references/04-sop.md` | Mengacu pedoman SOP Kemenkeu |
| **Arahan (Penetapan)** | Keputusan (KMK / Eselon I / Direktur) | `KEP-` / `KMK` | `references/05-keputusan.md` | Bookman Old Style 12 pt, F4 |
| **Arahan (Penugasan)** | Surat Perintah | `PRIN-` | `references/06-surat-perintah.md` | Arial 11 pt, A4 |
| **Arahan (Penugasan)** | Surat Tugas | `ST-` | `references/07-surat-tugas.md` | Arial 11 pt, A4 |
| **Korespondensi (Intern)** | Nota Dinas | `ND-` | `references/08-nota-dinas.md` | Arial 11 pt, A4 |
| **Korespondensi (Ekstern)** | Surat Dinas | `S-` | `references/09-surat-dinas.md` | Arial 11 pt, A4 |
| **Korespondensi** | Surat Undangan | `UND-` | `references/10-surat-undangan.md` | Arial 11 pt, A4 (Kartu: A5) |
| **Khusus** | Perjanjian (MoU / PKS) | Sesuai kesepakatan | `references/11-perjanjian.md` | Arial 11 pt, A4 |
| **Khusus** | Surat Kuasa | `SKU-` | `references/12-surat-kuasa.md` | Arial 11 pt, A4 |
| **Khusus** | Berita Acara | `BA-` | `references/13-berita-acara.md` | Arial 11 pt, A4 |
| **Khusus** | Surat Keterangan | `KET-` | `references/14-surat-keterangan.md` | Arial 11 pt, A4 |
| **Khusus** | Pengumuman | `PENG-` | `references/15-pengumuman.md` | Arial 11 pt, A4 |
| **Khusus** | Laporan | `LAP-` | `references/16-laporan.md` | Arial 11 pt, A4 |
| **Khusus** | Telaahan Staf | Tanpa nomor keluar | `references/17-telaahan-staf.md` | Arial 11 pt, A4 |
| **Khusus** | Notula | Tanpa nomor keluar | `references/18-notula.md` | Arial 11 pt, A4 |

---

## Ketentuan Dasar Global (Berlaku Lintas Seluruh Dokumen)

### 1. Enam Asas & Kaidah Bahasa
Patuhi asas **efektif dan efisien**, **pembakuan**, **pertanggungjawaban**, **keterkaitan**, **kecepatan dan ketepatan**, serta **keamanan**. Gunakan Bahasa Indonesia yang jelas, tepat, baku, baik, dan benar mengacu pada Pedoman Umum Ejaan Bahasa Indonesia (PUEBI).

### 2. Tipografi, Kertas & Batas Tepi (Default vs. Pengecualian)

| Parameter | Ketentuan Umum (Default) | Pengecualian (Peraturan & Keputusan) |
| :--- | :--- | :--- |
| **Jenis & Ukuran Huruf** | `Arial` (7, 9, 11, 13 pt; batang tubuh `11 pt`) | `Bookman Old Style 12 pt` (termasuk lampiran) |
| **Ukuran Kertas** | `A4` (`297 × 210 mm`), HVS putih | `F4` (`21 × 33 cm`); Kartu Undangan: `A5` (`210 × 148 mm`) |
| **Margin Atas** | Min. `1 cm` (dengan Kop) / `2 cm` (tanpa Kop) | `8 cm` (Hal. 1), `3 cm` (Hal. 2 dst.) |
| **Margin Bawah** | Min. `2 cm` | `2,5 cm` |
| **Margin Kiri** | Min. `2,5 cm` | `2,5 cm` |
| **Margin Kanan** | Min. `2 cm` | `2,5 cm` |
| **Paragraf & Spasi** | Takuk (*indent*) `± 6 ketuk/spasi`; Bab–Judul: 2 spasi; Judul >1 baris: 1 spasi; Judul Bab–Subjudul: 4 spasi; Subjudul–Uraian: 2 spasi | Line spacing `1,5`, Before `0 pt`, After `0 pt` |
| **Nomor Halaman** | Angka Arab simetris di tengah atas (kecuali hal. 1 / hal. berkop) | Simetris di tengah atas |

### 3. Kepala Naskah Dinas (Kop)
- **Jabatan Menteri Keuangan:** Lambang Negara (Garuda Pancasila warna kuning emas) diikuti 2 baris simetris kapital: `MENTERI KEUANGAN` dan `REPUBLIK INDONESIA`. Digunakan untuk naskah yang ditandatangani Menteri Keuangan, Plt./Plh. Menteri Keuangan, atau pejabat `a.n.` Menteri Keuangan.
- **Unit Organisasi (Eselon I / Eselon II / Kanwil / Kantor Pelayanan):**
  - Logo Kementerian Keuangan segi lima sama sisi (ukuran sisi 14–17 mm, warna hitam) di sebelah kiri.
  - Baris 1: `KEMENTERIAN KEUANGAN REPUBLIK INDONESIA` (`Arial 13 pt`, **Tebal**).
  - Baris 2–3: Nama Unit Eselon I & Nama Unit Eselon II / Kanwil / Kantor Pelayanan (`Arial 11 pt`, **Tebal**).
  - Alamat, telepon, faksimile, situs/laman (`Arial 7 pt`).
  - Garis pemisah horizontal penuh selebar ruang tulisan dengan tebal `1½ pt`.

### 4. Sifat Naskah Dinas
- **Tingkat Keamanan:** Sangat Rahasia (`SR`), Rahasia (`R`), Terbatas (`T`), Biasa (`B`).
- **Kecepatan Penyampaian:** Sangat Segera (≤ 24 jam hari kerja), Segera (≤ 2×24 jam hari kerja), Biasa (≤ 3×24 jam hari kerja).
- **Aturan:** Boleh digabung (misal `Sangat Segera - Rahasia`). Jika kecepatan **dan** keamanan keduanya `Biasa`, baris `Sifat` **tidak perlu dicantumkan**.

### 5. Tujuan Naskah Dinas
- Ditujukan kepada **nama jabatan** (bukan identitas non-individual seperti nama kantor/kementerian semata).
- Sebutan `Bapak`, `Ibu`, atau `Sdr.` hanya dipakai jika diikuti nama orang.
- Gunakan `u.p.` (*untuk perhatian*) bila penyelesaian substansi cukup ditangani pejabat tertentu di bawah pimpinan penerima utama.

### 6. Lampiran
- Jika > 1 lampiran, beri nomor urut angka Romawi (`LAMPIRAN I`, `LAMPIRAN II`, dst.).
- **Naskah Dinas Arahan:** Menyatu di pojok kanan atas halaman pertama lampiran.
- **Selain Naskah Dinas Arahan:** 4 baris: `LAMPIRAN` (`Arial 11 pt`), Jenis Naskah Dinas & Jabatan Penerbit (`Arial 9 pt`), `Nomor : ...` (`Arial 9 pt`), `Tanggal : ...` (`Arial 9 pt`).
- Setiap lampiran **wajib ditandatangani** oleh pejabat berwenang.

### 7. Ruang Tanda Tangan & Pelimpahan Kewenangan
- Posisi: Margin kanan bawah, min. 2 spasi setelah kalimat terakhir, jarak ± 3 cm dari tepi kanan kertas.
- Panjang baris maksimal: **41 karakter** (jika lebih, pecah menjadi 2 baris).
- Nama jabatan pada baris pertama **tidak boleh disingkat**; baris kedua setelah `a.n.` atau `u.b.` boleh disingkat.
- **Kapitalisasi:**
  - *Peraturan & Keputusan:* Jabatan & Nama **HURUF KAPITAL SEMUA**, jabatan diakhiri koma (`,`), tanpa gelar & tanpa NIP.
  - *Naskah Dinas Lainnya:* Jabatan & Nama **Huruf Awal Kapital (Title Case)**, tanpa tanda baca di akhir, tanpa gelar & tanpa NIP.
- **TTE (Aplikasi Nadine):** Cantumkan `Ditandatangani secara elektronik` pada ruang tanda tangan (setara 6 spasi).
- **Mandat & Pelaksana:** `a.n.` (atas nama — wajib ditembuskan kepada pejabat pemberi kewenangan), `u.b.` (untuk beliau), `Plt.` (Pelaksana Tugas), `Plh.` (Pelaksana Harian).

### 8. Tembusan
- Ditulis lengkap `Tembusan:` di margin kiri bawah, **tanpa garis bawah**.
- **Dilarang** memakai frasa `"Kepada Yth."` atau `"Disampaikan kepada Yth."`.
- Butir bernomor angka Arab (`1.`, `2.`, dst.), **tidak diakhiri tanda baca** dan tanpa kata penghubung (`dan`).
- *Pengecualian:* Keputusan menggunakan `Salinan Keputusan ... ini disampaikan kepada:`.

### 9. Rujukan, Naskah Bersama & Bahasa Asing
- **Rujukan:** Ditulis pada alinea pembuka; jika > 1 urutkan **kronologis**. Wajib dicantumkan pada Surat Dinas ke instansi nonpemerintah.
- **Naskah Dinas Bersama (≥ 2 unit, kecuali Peraturan):** Kop pakai unit inisiator (*lead*); penomoran urut dari *lead* lalu unit lain di bawahnya; penanda tangan *lead* di **kanan**, unit lain di **kiri** (maks. 2 per baris, baris berikutnya dari kiri ke kanan).
- **Bahasa Asing (Inggris):** Mengacu format Bahasa Indonesia; nama unit/jabatan merujuk `tnd.kemenkeu.go.id`; terminologi merujuk KMK standar terminologi Bahasa Inggris Kemenkeu.
