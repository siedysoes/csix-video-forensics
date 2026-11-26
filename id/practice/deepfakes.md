# Deepfake & Video Sintetis

Deepfake adalah media yang dihasilkan atau diubah oleh kecerdasan buatan (AI). Forensik video tidak bisa sekadar "mendeteksi deepfake" dengan satu trik: generator, perangkat lunak pengeditan, dan alat deteksi semuanya berubah dengan cepat. Artikel ini hanya untuk edukasi dan analisis yang sah — periksalah video yang Anda miliki atau yang diizinkan untuk Anda pelajari, dan anggap setiap pengamatan sebagai petunjuk, bukan bukti.

## Tiga kategori utama

| Kategori | Apa yang terjadi | Contoh sederhana |
|---|---|---|
| Pertukaran wajah (face swap) | Wajah satu orang dipetakan ke tubuh orang lain | Wajah tokoh publik muncul pada klip orang lain |
| Sinkronisasi bibir (lip sync) / boneka yang digerakkan audio | Gerakan mulut dan wajah mengikuti audio baru | Seorang pembicara tampak mengucapkan kata-kata yang tidak pernah ia ucapkan |
| Video yang sepenuhnya dihasilkan (sintetis) | Sebuah model membuat frame-frame, sering kali dari perintah teks (text prompt) | Adegan pendek yang tidak pernah direkam |

Kategori-kategori ini saling tumpang tindih: sebuah klip dapat menggabungkan pertukaran wajah dengan audio yang dihasilkan. Model dan produk berkembang sangat cepat, termasuk sistem teks-ke-video (text-to-video) — verifikasi detail terkini dalam dokumentasi resmi/makalah alat tersebut sebelum menyebut generator atau detektor tertentu sebagai sumber atau solusi.

## Petunjuk visual yang mungkin — masing-masing hanya sinyal

- **Pencahayaan dan bayangan:** arah atau intensitas yang tidak cocok dengan adegan; pantulan yang tidak mengenai subjek.
- **Tepian:** distorsi (warping), perpaduan yang terlalu lembut, atau kedipan pada batas antara wajah dan rambut, rahang, atau latar belakang.
- **Mata dan kedipan:** frekuensi kedipan yang tidak wajar, mata yang tampak "berkaca", atau gerakan mata yang tidak mengikuti adegan.
- **Mulut dan gigi:** bentuk gigi atau lidah yang berubah antarframe, atau bentuk bibir yang ketinggalan dari ucapan.
- **Kedipan temporal (temporal flicker):** tekstur dan detail yang berkedip atau berubah saat orang tersebut diam.
- **Tekstur kulit:** area yang terlalu halus atau tidak cocok dibandingkan kulit di sekitarnya.
- **Deformasi latar belakang:** dinding atau benda yang melengkung mengikuti subjek yang bergerak.

Tidak ada satu pun dari hal-hal tersebut yang membuktikan manipulasi. Kamera yang goyah, cahaya redup, codec yang ketat, atau filter platform yang berat dapat menciptakan efek serupa pada video asli.

## Petunjuk audio

Dengarkan juga, bukan hanya menonton:

- **Ketidaksesuaian prosodi (prosody):** ritme, aksen, atau emosi yang terasa terlepas dari kata-kata atau dari orang tersebut.
- **Kesalahan sinkronisasi bibir (lip sync):** bentuk mulut yang muncul terlalu awal, terlambat, atau tidak sesuai dengan suara.
- **Ketidaksesuaian suara ruangan (room tone):** perubahan mendadak pada desis latar, gema, atau suara kerumunan, atau suara yang terasa "kering" di ruangan yang bergema.

## Apa yang bisa dan tidak bisa dilakukan detektor

Detektor deepfake otomatis memang ada, dan dapat menjadi langkah penyaringan (triage) yang berguna. Akurasinya menurun saat menghadapi generator baru, pengkodean ulang, kompresi, dan perubahan yang sengaja dirancang untuk mengelabui (adversarial). Persentase skor dari detektor bukanlah bukti keaslian, dan skor rendah tidak membuktikan bahwa video itu asli. Jika Anda menggunakannya, catat nama, versi, pengaturan, dan hash file input, serta verifikasi detail terkini dalam dokumentasi resmi/makalah alat tersebut karena kemampuan dan klaim akurasi sering berubah.

## Alur kerja pemula yang hati-hati

1. Kerjalah pada **salinan** dan catat hash dari file aslinya.
2. Tonton dengan kecepatan normal, lalu ekstrak frame dan telusuri satu per satu secara perlahan.
3. Catat setiap petunjuk secara terpisah dengan cap waktu (timestamp) — jangan beri label pada seluruh video terlebih dahulu.
4. Periksa audio dan suara ruangan pada momen yang sama.
5. Cobalah menemukan salinan paling awal melalui verifikasi sumber; konteks sering kali menyelesaikan pertanyaan ini.
6. Pertimbangkan penjelasan yang wajar: pengeditan, filter, pengkodean ulang, atau rekaman yang bising.
7. Tuliskan kesimpulan dengan tingkat keyakinan (confidence level) dan keterbatasan, dengan kalimat seperti "sesuai dengan pengeditan" atau "tidak dapat disimpulkan".

## Pelaporan yang bertanggung jawab

Jangan menuduh seseorang hanya berdasarkan heuristik. Sampaikan apa yang Anda amati, seberapa yakin Anda, dan apa yang tidak dapat Anda periksa. Jika orang-orang nyata muncul dalam video, lindungi privasi mereka dan ikuti kebijakan pelaporan organisasi Anda.

## Lihat juga

- [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md)
- [Artefak Frame & Petunjuk Kompresi](../techniques/frame-artifacts.md)
- [Konsistensi Audio & Video](../techniques/audio-video-consistency.md)
- [Verifikasi Sumber & Pencarian Terbalik](../techniques/source-verification.md)
- [Melaporkan Temuan Secara Bertanggung Jawab](reporting-findings.md)
