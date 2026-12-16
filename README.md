# Perubahan dan arahan penggunaan lahan di Balikpapan

**Kalimantan Timur · 2014 dan 2022**  
Tugas akhir 2022 · Politeknik Pertanian Negeri Samarinda · Analis GIS

Bagaimana penggunaan lahan di Balikpapan berubah dalam delapan tahun? Saya membandingkan citra Landsat dari dua tahun pengamatan, lalu menilai kesesuaian penggunaan lahan tahun 2022 dengan Rencana Tata Ruang Wilayah (RTRW).

## Hasil utama

Saya mengidentifikasi **16 pola perubahan utama**. Hasil tumpang susun peta menunjukkan **20.712,02 ha** penggunaan lahan tahun 2022 berbeda dari peruntukan ruang dalam RTRW. Angka ini mengukur perbedaan terhadap rencana ruang, sedangkan peta perubahan membandingkan dua tahun pengamatan.

[![Peta penggunaan lahan Balikpapan tahun 2014 dan 2022](assets/penggunaan.jpg)](assets/penggunaan.jpg)

## Alur metode pengerjaan

[Baca panduan langkah demi langkah (.txt)](Metode-Balikpapan.txt)

1. Saya mengoreksi citra Landsat dengan metode *Dark Object Subtraction* (DOS), lalu menerapkan klasifikasi terbimbing.
2. Saya membandingkan lima kelas penggunaan lahan di kedua tahun pengamatan, yaitu nonpertanian, pertanian, lahan terbuka, lahan terbangun, dan badan air.
3. Saya menumpangsusunkan hasil klasifikasi 2022 dengan pola ruang RTRW untuk menemukan lokasi yang perlu ditinjau dalam penyusunan arahan penggunaan lahan.
4. Saya menggunakan analisis skalogram untuk membandingkan tingkat perkembangan wilayah antar kecamatan. Balikpapan Kota dan Balikpapan Utara cenderung menempati hierarki lebih tinggi.

| Perubahan antartahun | Kesesuaian dengan RTRW pada 2022 |
|---|---|
| [![Pola perubahan lahan](assets/perubahan.jpg)](assets/perubahan.jpg) | [![Perbedaan terhadap alokasi ruang](assets/rtrw.jpg)](assets/rtrw.jpg) |

**Perangkat** · ArcGIS dan QGIS  
**Bahan analisis** · Citra Landsat, pola ruang RTRW Kota Balikpapan, dan statistik wilayah Kota Balikpapan
