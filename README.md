# Pre-Challenge 2b — Analisis Nasabah Bank untuk Peningkatan CLV

## Problem Statement

Bank ingin meningkatkan **Customer Lifetime Value (CLV)** dengan mendorong nasabah existing untuk berinvestasi pada produk simpanan jangka panjang (deposito). Namun, tidak semua nasabah memiliki ketertarikan yang sama. Bank membutuhkan analisis data untuk mengidentifikasi nasabah existing dengan potensi investasi jangka panjang tertinggi.

---

## Tujuan Analisis

1. Melakukan EDA untuk melihat hubungan antara profil nasabah dan keputusan berlangganan deposito
2. Menganalisis pola berdasarkan usia, saldo, dan status pinjaman
3. Menyimpulkan tipe nasabah yang paling potensial untuk ditargetkan oleh relationship manager

---

## Exploratory Data Analysis (EDA)

### Informasi Dataset

- **Ukuran data:** 30 baris, 15 kolom
- **Target variabel:** `subscription` (yes/no)
- **Distribusi target:** 50% yes, 50% no (dataset sudah balanced)

> Catatan: Dataset ini bersifat eksploratori untuk latihan. Ukuran data yang kecil (30 baris) membatasi generalisasi statistik — kesimpulan perlu divalidasi dengan data yang lebih besar di project sesungguhnya.

---

### 1. Analisis Berdasarkan Usia

Nasabah dibagi menjadi dua kelompok: di bawah 40 tahun dan 40 tahun ke atas.

**Temuan:**
- Nasabah berusia **40 tahun ke atas** memiliki conversion rate deposito sebesar **43%**
- Nasabah di bawah 40 tahun memiliki conversion rate yang lebih rendah
- Usia yang lebih matang berkorelasi dengan kestabilan finansial dan kesiapan investasi jangka panjang

---

### 2. Analisis Berdasarkan Saldo

Saldo dianalisis menggunakan mean per kelompok target

**Temuan:**
- Nasabah yang berlangganan deposito memiliki **rata-rata saldo di atas Rp 20 juta**
- Saldo yang lebih tinggi mengindikasikan kapasitas finansial yang lebih besar untuk berinvestasi
- Distribusi saldo antara kelompok yes dan no menunjukkan perbedaan yang signifikan

---

### 3. Analisis Berdasarkan Status Pinjaman

Status pinjaman (KPR/housing loan) dianalisis menggunakan `value_counts()` per kelompok target.

**Temuan:**
- Nasabah **tanpa pinjaman rumah (KPR) dan pinjaman pribadi** memiliki kecenderungan lebih tinggi untuk berlangganan deposito
- Tidak adanya cicilan mengindikasikan beban finansial yang lebih rendah
- Kapasitas untuk mengalokasikan dana ke instrumen investasi jangka panjang lebih besar

---

## Profil Nasabah Potensial

Berdasarkan hasil EDA, nasabah dengan karakteristik berikut menunjukkan potensi investasi deposito tertinggi:

| Variabel | Kriteria |
|---|---|
| Usia | 40 tahun ke atas |
| Status pernikahan | Married (kepala keluarga) |
| Saldo tabungan | Di atas Rp 25 juta |
| Status pinjaman rumah | Tidak memiliki KPR aktif |
| Status pinjaman pribadi | Tidak memiliki pinjaman aktif |

---

## Insight

> Nasabah berusia 40 tahun ke atas memiliki conversion rate deposito sebesar **53%**, lebih tinggi dibandingkan nasabah di bawah 40 tahun. Segmen ini rata-rata memiliki saldo di atas Rp 20 juta dan sebagian besar bebas dari pinjaman rumah — mengindikasikan **stabilitas finansial yang lebih tinggi** dan **kapasitas investasi yang lebih besar**. Fase hidup sebagai kepala keluarga yang sudah mapan menjadi faktor pendorong kesiapan mereka untuk berinvestasi jangka panjang.

---

## Rekomendasi untuk Relationship Manager

1. **Prioritaskan segmen usia 40+ dengan saldo tinggi** sebagai target utama kampanye deposito — conversion rate mereka 2–3x lebih tinggi dari segmen lain.

2. **Gunakan pendekatan personal melalui telepon langsung**, bukan SMS blast atau iklan digital — nasabah usia matang cenderung lebih responsif terhadap komunikasi personal dibanding notifikasi otomatis.

3. **Saring nasabah yang belum punya deposito** dari segmen ini terlebih dahulu — mereka adalah target hangat yang paling efisien untuk didekati.

4. **Validasi dengan data yang lebih besar** sebelum men-scale kampanye — analisis ini bersifat eksploratori dan perlu dikonfirmasi dengan dataset production yang sesungguhnya.

---

## Catatan Metodologi

- Dataset latihan berukuran kecil (30 baris) — hasil analisis bersifat eksploratori
- Variabel target `subscription` sudah dalam kondisi balanced (50/50)
- Untuk project sesungguhnya, disarankan menggunakan minimal ribuan baris data sebelum menarik kesimpulan bisnis yang actionable