# Artefak Frame & Petunjuk Kompresi

> **Ruang lingkup:** artikel ini hanya untuk edukasi dan analisis yang sah.
> Periksalah media yang Anda miliki atau yang boleh Anda periksa. Pola kompresi
> adalah **sinyal**, bukan bukti, dan encode ulang bisa menghapusnya atau bahkan
> menciptakannya.

Codec video lossy (kompresi yang membuang sebagian data) menghemat ruang dengan
bekerja pada blok-blok kecil dan memprediksi apa yang harus tetap sama antarframe.
Jalan pintas ini meninggalkan pola yang terlihat. Belajar mengenali pola
membantu Anda mengajukan pertanyaan yang lebih baik tentang sebuah klip, tetapi
pola itu sendiri tidak pernah menyelesaikan pertanyaan keaslian.

## Mengapa pola muncul

Codec membagi frame menjadi blok-blok (sering disebut macroblock) dan mengodekan
perubahan dari frame sebelumnya atau berikutnya, bukan setiap piksel. Sebuah
keyframe (frame kunci) memulai grup gambar baru (group of pictures, GOP); frame
prediksi (predicted frame) menggunakan kembali informasi sebelumnya. Saat sebuah
adegan disunting atau segmen di-encode ulang, struktur blok dan pola prediksi
bisa berubah. Itulah petunjuknya — dan juga jebakannya, karena pemrosesan
platform biasa mengubahnya juga.

## Petunjuk umum yang perlu dicari

| Petunjuk | Tampilannya |
|---|---|
| Blocking / tiling (pola kotak) | Grid kotak yang terlihat, terutama di area datar atau penuh detail. |
| Banding (pita warna bertahap) | Pita warna bertingkat di langit, dinding, atau gradasi halus lainnya. |
| Ringing / mosquito noise (dering dan bintik kabur) | Bintik atau halo kabur dekat tepi tajam dan teks. |
| Ghosting atau tepi ganda | Garis luar yang belepotan akibat pencampuran frame atau interpolasi. |
| Lonjakan kualitas mendadak | Satu shot terasa jauh lebih lembut atau lebih tajam daripada tetangganya. |
| Frame duplikat / terlewat | Gerakan tersendat atau bertahan lebih lama dari seharusnya. |
| Interval keyframe yang tidak teratur | Ritme kemunculan keyframe berubah di sebuah potongan. |
| Penajaman atau peredaman bising (denoising) yang tidak konsisten | Perlakuan terhadap tekstur atau bising berubah antarsegmen. |
| Kedip temporal (temporal flicker) | Kecerahan atau detail berdenyut dari frame ke frame. |

## Cara melihat dengan benar

Jangan menilai satu gambar diam saja. Bandingkan **frame tetangga** dan
perhatikan gerakan: telusuri urutan pendek secara perlahan, lalu ulang berulang
kali. Tanyakan apakah sebuah petunjuk hanya muncul di sebuah potongan, mengikuti
objek yang bergerak, atau tersebar di seluruh klip. Perbedaan yang muncul di
setiap frame mungkin sekadar kompresi platform; perbedaan yang hanya ada di satu
area atau segmen adalah petunjuk yang lebih berguna.

Buat catatan sederhana: timecode, frame yang Anda periksa, kecepatan putar, dan
apa yang Anda lihat. Jika Anda memakai alat untuk mencantumkan frame atau
keyframe, **periksa detail terkini di dokumentasi resmi alat** — perintah dan
kolom yang dilaporkan berubah antarversi, dan tidak ada penampil yang akurat
secara universal.

## Batasan dan langkah berikutnya

- Penyuntingan bisa meninggalkan kualitas kompresi yang berbeda antarsegmen,
  tetapi encode ulang bisa menghapus perbedaan itu sama sekali.
- Encode ulang juga bisa *menciptakan* blocking, banding, atau kedip yang
  tampak seperti bukti penyuntingan.
- Kamera dan aplikasi yang berbeda menerapkan penajaman dan pengurangan bising
  yang sangat berbeda secara bawaan.
- Jika memungkinkan, bandingkan dengan klip kontrol yang diketahui, dan
  perlakukan temuan apa pun sebagai satu bagian dari pemeriksaan berlapis yang
  dijelaskan dalam [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md).

Sorotan ELA yang cerah adalah cara lain untuk menemukan perbedaan terlokalisasi;
lihat [Error Level Analysis (ELA)](error-level-analysis.md). Untuk wajah
sintetis dan gerakan yang dihasilkan mesin, petunjuk kompresi saja terlalu
lemah — bacalah [Deepfake & Video Sintetis](../practice/deepfakes.md).

## Lihat juga

- [File Video, Container & Codec](../fundamentals/video-file-basics.md)
- [Error Level Analysis (ELA)](error-level-analysis.md)
- [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md)
- [Deepfake & Video Sintetis](../practice/deepfakes.md)
