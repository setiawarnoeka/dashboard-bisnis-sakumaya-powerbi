# Dashboard Kesehatan Bisnis Sakumaya (Power BI)

Dashboard Power BI tiga halaman untuk menjawab satu pertanyaan bisnis:

> **Seberapa sehat bisnis Sakumaya (bank digital fiktif), dan bagian mana yang harus diprioritaskan manajemen untuk diperbaiki?**

## Data

- Sumber: dataset sintetis **Sakumaya: Bank Digital (FinTech)** dari Ngulik Data.
- Isi: 5 tabel (`customers`, `accounts`, `transactions`, `loans`, `cards`), sekitar 13.300 baris, periode Jan 2022 – Feb 2025.
- **Data ini fiktif**, sehingga temuan di bawah menggambarkan data ini, bukan kondisi bank yang sebenarnya.

## Tools dan teknik

- Power BI Desktop
- Pemodelan data: relasi satu-ke-banyak antar tabel dan tabel tanggal terpisah (`Dim_Date`)
- DAX: measure untuk KPI, `CALCULATE` untuk filter bersyarat, `DIVIDE`, dan kolom kalkulasi
- Desain: tata letak per halaman dengan kotak Temuan Utama, Rekomendasi, dan Catatan Data

## Isi dashboard

**Halaman 1 – Kesehatan (Overview)**
KPI (jumlah dan nilai transaksi, rasio transaksi gagal, total AUM, total nasabah), tren nilai transaksi bulanan, status KYC, serta saldo per tier.

**Halaman 2 – Risiko**
Total sisa pinjaman, pinjaman bermasalah, rasio NPL, NPL per jenis pinjaman, status pinjaman, serta transaksi gagal per channel dan kategori merchant.

**Halaman 3 – Nasabah dan Produk**
Sebaran nasabah per kota, transaksi per kategori dan channel, kartu per tipe dan status, serta perbandingan nasabah referral dan direct.

## Temuan utama

- Nilai transaksi stabil di kisaran Rp2 miliar per bulan, tanpa tren pertumbuhan yang jelas.
- 70% nasabah sudah terverifikasi (KYC); 30% sisanya masih pending, unverified, atau ditolak.
- Rata-rata saldo per rekening hampir sama di semua tier (Rp63–87 juta), sehingga tier belum mencerminkan besar saldo.
- Rasio NPL sekitar 17,5% dari total sisa pinjaman, paling tinggi pada kredit barang (sekitar 28%).
- Transaksi gagal sebesar 2% dan relatif merata; tertinggi di mobile app dan kategori food delivery.
- Sekitar 60% transaksi lewat mobile app; 150 rekening dormant (12,5%) dan 100 kartu diblokir (12,5%).

**Kesimpulan:** bisnis Sakumaya stabil tetapi belum bertumbuh. Prioritas utamanya adalah menurunkan risiko kredit (terutama kredit barang) dan memperbaiki kualitas nasabah (verifikasi KYC dan pengaktifan rekening dormant).

## Keterbatasan

- Data sintetis, sehingga pola yang terlihat belum tentu mewakili kondisi nyata.
- Kredit barang hanya 50 pinjaman, jadi persentasenya sensitif terhadap perubahan kecil.
- Hanya ada 200 transaksi gagal, sehingga perbedaan antar channel dan kategori kecil dan belum tentu bermakna.
- Selisih rata-rata saldo antara nasabah referral dan direct kecil.

## Tampilan

![Halaman 1](images/halaman-1-kesehatan.png)
![Halaman 2](images/halaman-2-risiko.png)
![Halaman 3](images/halaman-3-nasabah-produk.png)

## Cara membuka

1. Unduh `Dashboard_Sakumaya.pbix` dari repositori ini.
2. Buka dengan Power BI Desktop (Windows).

## Kontak

Eka Rezky Setiawarno
LinkedIn: <isi link LinkedIn></isi>[www.linkedin.com/in/setiawarno-eka](https://www.linkedin.com/in/setiawarno-eka)
Portofolio: https://portofolio-eka-rezky-data-analyst.vercel.app/
