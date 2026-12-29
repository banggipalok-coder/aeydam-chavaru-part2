# Chavaru Part 2: Surat di Loker Perpustakaan (grafik baru)

Isi, suara, dan subtitle sama dengan paket Part 2 sebelumnya; hanya lingkungan dan gerak kamera yang ditingkatkan. Rencana Part 3: `RENCANA-GRAFIK-PART-3.md`. Waktu render sekitar 1,5 kali paket lama.

1080 x 1920, 30 fps, 3660 frame (122,0 detik). Voiceover 118,81 detik dipakai utuh, ditambah 3,2 detik penutup untuk spanduk.

## Render di GitHub (untuk Muse)
1. Unggah seluruh isi folder ini ke repo, termasuk `.github` (folder tersembunyi).
2. Actions > `render-chavaru-part2` > Run workflow.
3. Hasil akhir ada di artefak `chavaru-part2-mp4`.

Alurnya: periksa (tabrakan semua frame, suara, subtitle), lalu 60 bagian x 61 frame, lalu digabung. Bila satu bagian gagal, cukup jalankan ulang bagian itu.

## Render di komputer sendiri
```
npm install
npx playwright-core install chromium      # atau: export CHROME=/lokasi/google-chrome
node check.mjs
RESUME=1 node render.mjs frames 0-3659    # GPU=1 bila ada kartu grafis; RESUME melanjutkan yang terputus
bash gabung.sh "chavaru-part2.mp4"
```

## Library dan aset
Tidak ada library atau aset baru yang harus dicari. Semua sudah ada di dalam zip, kecuali yang ditandai *unduh*.
- three.js r160 (`web/lib`, lisensi MIT)
- Font Anton (subtitle dan papan), DejaVu Serif Bold Italic (`web/font/Tulis.ttf`, tulisan surat)
- Dua tekstur foto lama: `web/tex/leafy_grass.jpg`, `web/tex/mossy_rock.jpg`
- *Unduh*: `playwright-core` (lewat npm install), Chrome/Chromium, Node 22, ffmpeg. Di GitHub Actions semuanya otomatis.
- Semua bunyi dan musik disintesis dari kode, tanpa sampel.

## Berkas penting
| Berkas | Isi |
|---|---|
| `web/animasi.js` | 49 shot: waktu, kamera, cahaya, akting |
| `web/peristiwa.js` | satu daftar waktu kejadian, dipakai gambar dan bunyi |
| `web/kamera.js` | gerak kamera, whip pan, dissolve |
| `web/prop1.js` | perahu, tas, pintu loker 17, lampu jalan, spanduk, kabut, riak, percik |
| `web/nando.js` | tokoh baru Nando, senter, buku plastik |
| `web/prop2.js`, `web/jalur.js` | motor bebek, lintasannya, ujung darat dermaga, bel, genangan |
| `web/grafik3.js` | air, kayu, papan basah, tali, ban, hujan, lentera |
| `web/sorot.js` | cahaya senter volumetrik dan sorot lampu motor |
| `web/makro2.js` | close-up tangan basah, plastik, buku berstempel, kartu loker 17 |
| `web/makro.js`, `web/surat.js` | tangan close-up, buku, surat, sosok di air |
| `web/tokoh.js`, `sisi.js`, `gerak.js` | tokoh terkunci, tidak diubah |
| `buat-suara.mjs` | SFX, musik, campuran (`campuran.wav`) |
| `buat-subtitle.mjs` | `subtitles.ass` |
| `tabrakan.mjs`, `check.mjs` | uji tabrakan dan gerbang sebelum render |

Mengganti tulisan spanduk: baris `SPANDUK` di `web/prop1.js`, lalu sesuaikan juga di `check.mjs`.
Mengubah waktu di `peristiwa.js`: jalankan ulang `node buat-suara.mjs`.

## Ciri tetap Nando (untuk Part 3)
18 tahun, lebih tinggi dan kurus dari Mada, kulit sawo matang, poni basah, bekas luka di alis kiri gambar, mata merah, kemeja putih lama yang kekecilan dengan bekas lencana dilepas, celana pendek biru tua, gelang tali jala hijau, kalung pelampung oranye, tanpa alas kaki. Semua ada di `web/nando.js`.

## Set
Hanya dermaga malam. Set part 1 tidak diubah; yang ditambah hanya ujung darat dermaga, untuk motor datang dan Rahman turun.
