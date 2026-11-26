# Error Level Analysis (ELA)

> **Ruang lingkup:** artikel ini hanya untuk edukasi dan analisis yang sah.
> Gunakan file yang Anda miliki atau yang boleh Anda periksa. ELA menghasilkan
> **sinyal**, bukan bukti, dan hasilnya sangat bergantung pada riwayat encode
> ulang video.

Error Level Analysis (ELA, atau analisis tingkat error) mengajukan pertanyaan
sederhana: *jika kita mengompresi gambar ini lagi pada kualitas yang diketahui,
bagian mana yang berubah paling banyak?* Area yang merespons kompresi ulang
secara berbeda dari sekitarnya bisa menjadi petunjuk bahwa area itu disisipkan
atau disunting. ELA adalah heuristik, bukan alat pendeteksi kebohongan.

## Ide dasarnya

ELA awalnya adalah teknik untuk **gambar JPEG**. Untuk video, pendekatan umum
pemula adalah mengekstrak frame diam lalu menerapkan metode gambar pada frame
tersebut. Anda membandingkan frame asli dengan salinan yang sengaja di-encode
ulang pada tingkat kualitas tetap. Perbandingan itu menyoroti area dengan tingkat
error lebih tinggi — tempat yang tampak seolah dikompresi berbeda dari bagian
frame lainnya.

Asumsi utamanya adalah seluruh frame awalnya memiliki kompresi yang kurang
lebih seragam. Video nyata sering melanggar asumsi ini, itulah sebabnya satu
area ELA yang cerah sendirian hampir tidak berarti apa-apa.

## Alur kerja dasar

1. Kerjalah dari salinan yang sudah dijaga; catat lebih dulu hash file asli.
2. Ekstrak frame pada laju yang dipilih (misalnya satu per detik, atau di
   sekitar momen yang mencurigakan).
3. Buat salinan yang di-encode ulang dengan pengaturan **kualitas tetap**.
4. Bandingkan setiap frame asli dengan salinannya dan lihat perbedaan per
   piksel, biasanya diperbesar agar polanya terlihat.
5. Cari area yang **terlokalisasi** dan menonjol dari sekitarnya, lalu cek
   apakah area itu bertahan di frame-frame tetangga.

Perintah, filter, dan skala kualitas berbeda antaralat dan antarversi.
**Periksa detail terkini di dokumentasi resmi alat** — misalnya di dokumentasi
ffmpeg atau ImageMagick — sebelum menjalankan perintah tertentu. Tidak ada alat
yang akurat secara universal.

## Apa yang bisa mengubah hasil

| Faktor | Mengapa penting |
|---|---|
| Kompresi awal (baseline compression) | Frame yang sudah sangat terkompresi bereaksi berbeda dari frame yang ringan kompresinya. |
| Jarak antar keyframe (frame kunci) | *Keyframe* dan frame prediksi (predicted frame) menyimpan error secara berbeda, sehingga frame di sekitarnya bisa tampak tidak konsisten. |
| Encode ulang platform | Platform medsos meng-encode ulang unggahan, sering kali lebih dari sekali, sehingga membentuk ulang seluruh sinyal. |
| Perubahan resolusi | Mengubah ukuran mengubah pola piksel dan bisa menciptakan perbedaan palsu. |
| Bising acak / grain | Bising sensor atau grain yang ditambahkan menaikkan tingkat perbedaan di mana-mana. |

## Kalibrasi, lalu tetap rendah hati

Jalankan proses yang sama pada **kontrol yang diketahui (known control)**:
klip yang tidak disentuh dari sumber sejenis, diproses dengan pengaturan yang
identik. Bandingkan yang belum diketahui hanya dengan kontrol itu. Jika kontrol
menunjukkan pola yang serupa, hasil Anda tidak berguna.

Sorotan yang terlokalisasi adalah **petunjuk** untuk diselidiki lebih lanjut
dengan [Artefak Frame & Petunjuk Kompresi](frame-artifacts.md) dan bukti sumber.
Hasil itu bukan bukti penyuntingan, dan hasil ELA yang bersih pun tidak
membuktikan sebuah video asli. Catat pengaturan kualitas, laju frame, versi
alat, dan setiap langkah agar pemeriksaan Anda bisa diulang. Untuk pedoman
merumuskan kesimpulan, lihat [Melaporkan Temuan Secara Bertanggung Jawab](../practice/reporting-findings.md).

## Lihat juga

- [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md)
- [Artefak Frame & Petunjuk Kompresi](frame-artifacts.md)
- [Toolkit Forensik Pemula](../practice/forensic-toolkit.md)
- [Melaporkan Temuan Secara Bertanggung Jawab](../practice/reporting-findings.md)
