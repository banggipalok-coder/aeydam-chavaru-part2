# Rencana grafik Chavaru: Part 3 dan seterusnya

Referensi yang dianalisa: 50,4 detik, 30 fps, tetapi berkasnya hanya 360 x 640. Detail di bawah ukuran itu tidak bisa dinilai, jadi yang ditiru adalah tekniknya, bukan pikselnya. Tidak ada set, tokoh, atau papan nama referensi yang disalin.

## 1. Teknik referensi
| Unsur | Yang dilakukan referensi |
|---|---|
| Cahaya | Satu lampu hangat kecil melawan ruang hijau-biru dingin. Sumber lampunya selalu terlihat (bohlam, lentera, senter). |
| Air | Pantulan utuh lalu dipecah gelombang menjadi pita mendatar. Cahaya lampu menjadi jalur kuning memanjang. Ini penyumbang terbesar kesan HD. |
| Tekstur | Hanya 3 sampai 4 bahan yang ditonjolkan: seng, papan kayu, ban, dinding cat. Dinding sengaja polos supaya tokoh terbaca. |
| Properti | Ukuran benda nyata, sudut membulat, papan nama besar dengan huruf tebal. |
| Hujan | Garis tipis, jarang, hanya terbaca di depan bidang gelap, ditambah cincin tetes di air. |
| Kamera | Jarang dipotong setelah detik 18; bergeser menyambung dari tokoh ke tokoh dengan benda dekat lensa (ban) sebagai kedalaman. |
| Gerak | 1.512 frame, tidak ada frame kembar. Gerak cepat diberi kabur gerak. Benda kecil (sandal, ban) terus hanyut. |
| Label | Kiri atas: nomor episode dan judul di awal, lalu mengecil menjadi "EP 1/3". |
| Penutup | Label berubah menjadi "BERSAMBUNG KE EPISODE 2" ditambah satu kalimat pertanyaan. |

## 2. Chavaru dibandingkan referensi
Masih burik atau kaku (Part 1 dan 2):
- Air: normal dihitung dari selisih antarpiksel, pantulan setengah resolusi dan dikaburkan. Riak hanya cincin putih yang ditempel.
- Papan kayu: derau yang ditarik panjang, jadi terlihat meleleh saat close-up. Tanpa serat, mata kayu, dan paku.
- Ban motor: potongan tabung yang tidak bersambung, ada celah putih. Tali: tabung polos.
- Kamera: di kunci tengah, laju turun ke sekitar 31% rata-rata, jadi terasa berhenti-jalan.
- Kelapa, tali, dan bukit tidak bergerak atau polos.

Sudah dekat atau setara: ketajaman tokoh, sorot senter bervolume, bayangan sudut, bloom, proporsi set, dan papan nama warung.

## 3. Sudah dikerjakan di paket ini
| Bagian | Perubahan | Berkas |
|---|---|---|
| Air dermaga | Enam lapis gelombang, pantulan resolusi penuh yang pecah, jalur cahaya bulan dan lampu, riak yang ikut membengkokkan pantulan, busa tipis di tiang | `web/grafik3.js` |
| Kayu | Serat, mata kayu, retak, paku berkarat, tiap papan beda warna | `web/grafik3.js` |
| Papan basah | Memantulkan tokoh, lampu motor, dan lentera | `web/grafik3.js`, `web/main.js` |
| Properti | Ban utuh berkembang dan berjari-jari, tali tiga pilin, linggi perahu | `web/prop2.js`, `web/set.js` |
| Latar | Bukit bertajuk pohon, pantai berumput | `web/grafik3.js` |
| Gerak | Kamera menyambung antar kunci (laju kunci tengah 31% menjadi 78%), kabur gerak, kelapa dan tali bergoyang, perahu mengayun lebih terasa | `web/kamera.js`, `web/pasca.js`, `web/animasi.js` |
| Pilihan Part 3 | Hujan, lentera, label bagian | lihat di bawah |

## 4. Rencana Part 3
1. Air: pakai kamera rendah (0,3 sampai 0,6 m di atas air) minimal tiga kali, supaya pantulan memenuhi bawah layar.
2. Cahaya: satu lentera yang menyala di setiap shot lebar. Di `isi()`: `D.lentera: [[x, y, z, kuat]]`, maksimal dua.
3. Hujan: `D.hujan: 0..1`. Bintang dan bulan otomatis hilang. Pakai hanya bila naskah memang hujan.
4. Properti: satu benda dekat lensa di shot lebar (tali, peti, tiang), sedikit kabur.
5. Benda hanyut: daun kelapa, sandal, botol. Belum dibuat; dibuat bersama adegan Part 3.
6. Kamera: 3 kunci atau lebih per shot panjang tanpa menulis gaya. Lama shot rata-rata naik dari 2,5 ke 3 sampai 3,5 detik.
7. Label: `BAGIAN="3|Bel yang Berdering Sendiri" node buat-subtitle.mjs`.

## 5. Rencana chapter berikutnya
Urutan sesuai seringnya tampil: jalan kampung (tanah dan pagar masih datar), warung (dinding dan kemasan), kelas (dinding dan lantai), koridor loker (goresan cat). Kayu di semua set itu sudah ikut membaik; tanah, tembok, dan cat belum.

## 6. Batas jujur
- Ombak menghantam seperti di pembuka referensi: air kita permukaan datar bergelombang, bukan simulasi cairan. Ganti dengan riak, percikan, dan kamera rendah.
- Pantulan hanya di air dan papan dermaga. Logam dan kaca memantulkan ruang tiruan.
- Cahaya pantul antarbenda tidak dihitung; ditiru dengan lampu tambahan yang lembut.
- Tokoh adalah kartu 2D, jadi kamera tidak bisa memutari tokoh. Batas aman sekitar 30 derajat.

## Menguji
`node uji3.mjs folder` membuat empat stills hujan dan lentera. Sebelum render penuh, render dulu 5 detik (`node render.mjs frames 0-149`) dan periksa kelip air dan serat papan saat bergerak.
