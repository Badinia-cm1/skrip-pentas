# Skrip Pentas

Aplikasi untuk menghafal skrip, membuat raptai dan merujuk kata kunci semasa pembentangan menggunakan iPad. Dibina oleh Cikgu Abraham Bin Ebban, SMK Badin, Tuaran.

Pilih pembentangan dan versi skrip melalui menu di bahagian atas. Aplikasi menyimpan kemajuan setiap pembentangan secara berasingan.

| Pembentangan | Versi utama | Versi pendek |
|---|---|---|
| PostEd Colloquium 2026, UMS | Sasaran 8–9 minit | 3 minit untuk kecemasan |
| ZAP! Lab, Pitch Perfect JPN Sabah | 10 minit | 3 minit |

## Cara menggunakan aplikasi

1. **Peta** — Semak garis masa, tahap penguasaan setiap babak dan rekod raptai. Pilih **Uji ingatan rangka** untuk menguji urutan pembentangan.
2. **Latih** — Mulakan dengan teks penuh. Kurangkan bantuan secara berperingkat kepada huruf awal, kata kunci dan akhirnya paparan kosong. Pilih **Utamakan yang lemah** untuk mengulang babak yang masih sukar.
3. **Pentas** — Pilih **Kata kunci** atau **Teks penuh**. Laraskan saiz teks dengan **A−** dan **A+**. Gunakan **Tunjuk ayat penuh** jika terlupa sambungan ayat. **Pelan B** dan **S&J** boleh dibuka semasa pembentangan.
4. **Edit skrip** — Pilih versi yang ingin diubah, sunting teks dan tekan **Simpan**. Buka **Format skrip** untuk melihat cara menandakan babak, masa, kata kunci dan soalan.

## Audio latihan mengikut babak

Pilih **PostEd Colloquium 2026**, versi **8–9 minit**, kemudian buka **Latih**. Rakaman Sadaltager selama 8 minit 36 saat terbahagi kepada 10 klip mengikut masa mula setiap slaid.

1. Pilih babak dalam menu **Audio latihan**. Jika mahu melihat kesemua 10 babak, pilih **Semua bahagian** di atas.
2. Tekan butang main untuk mendengar sekali. Gunakan bar masa untuk mengulang bahagian yang sukar atau tekan **Dari awal** untuk memulakan semula klip.
3. Tandakan **Ulang babak** untuk mendengar klip yang sama berulang kali. Buang tanda pada pilihan itu untuk berhenti pada akhir klip atau tekan jeda untuk berhenti serta-merta.

Audio berhenti apabila anda bertukar babak. Untuk versi kecemasan, ZAP! Lab atau babak yang teks lisannya telah diubah, gunakan **Dengar sebutan**.

Kesemua klip MP3 disertakan dalam `index.html` (sekitar 7 MB). Fail WAV dan folder audio berasingan tidak diperlukan.

## Raptai PostEd 2026

Versi utama merangkumi **10 babak untuk 10 slaid utama**, 23 soalan berserta cadangan jawapan dan 7 tindakan Pelan B. Tempoh rasmi ialah 7–10 minit, diikuti 5 minit soal jawab. Jam menyasarkan 9 minit dengan tanda semakan pada minit ke-7 dan ke-8.

Dalam mod **Kata kunci**, skrip asal PostEd memaparkan poin ringkas bagi setiap babak. Kotak oren menunjukkan tindakan pada komputer. Tukar slaid pada komputer dan tekan **Seterusnya** pada iPad untuk menyelaraskan kedua-dua paparan.

| Masa sasaran | Slaid | Panduan |
|---|---|---|
| 4:30 | 7 | Terangkan peserta, data dan analisis. |
| 5:45 | 8 | Kaitkan jangkaan dapatan dengan setiap objektif. |
| 6:40 | 9 | Terangkan komponen di kanan, kemudian tunjukkan lakaran di kiri. |
| 7:55 | 10 | Rumuskan sumbangan kajian dan kekalkan soalan pada skrin ketika meminta pandangan panel. |

**Jika masa dipendekkan semasa pembentangan**, kekal dalam versi utama dan rujuk **Pelan B**. Pertukaran versi menetapkan semula jam dan membawa anda ke babak pertama. Pilih versi kecemasan sebelum bermula jika moderator sudah memaklumkan had masa yang lebih pendek.

## Simpanan dan kemas kini

Aplikasi menyimpan suntingan skrip, kemajuan latihan dan rekod raptai dalam `localStorage` pelayar. Data ini tidak diselaraskan antara peranti atau dihantar ke GitHub. Buat suntingan akhir pada iPad dan pelayar yang akan digunakan di pentas.

Apabila skrip asal PostEd dikemas kini, aplikasi mengekalkan suntingan peribadi. Untuk menggunakan versi asal terkini, buka **Edit skrip**, tekan **Salin teks** dan simpan salinan di tempat lain sebelum memilih **Pulih skrip asal**. Selepas suntingan peribadi, mod **Kata kunci** menggunakan tanda `*kata kunci*` dalam teks yang disimpan.

## Fail repositori

- [index.html](index.html) mengandungi aplikasi dan kedua-dua skrip pembentangan.
- [icon-180.png](icon-180.png) ialah ikon Skrin Utama iPad.

Letakkan kedua-dua fail dalam direktori yang sama. Buka `index.html` terus dalam pelayar atau terbitkan melalui GitHub Pages. Tiada proses binaan diperlukan.
