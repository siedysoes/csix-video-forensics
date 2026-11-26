# Toolkit Forensik Pemula

Anda tidak memerlukan perangkat lunak mahal untuk mulai belajar forensik video. Beberapa alat gratis yang berjalan secara lokal dapat mengungkap detail format, metadata, frame individu, audio, dan hash. Artikel ini hanya untuk edukasi dan analisis yang sah. Nama alat, perintah, dan format keluaran dapat berubah: verifikasi detail terkini dalam dokumentasi resmi masing-masing alat sebelum mengandalkan sebuah contoh.

## Aturan sebelum memulai

- **Kerjalah pada salinan.** Jangan pernah menganalisis satu-satunya salinan sebuah file.
- **Simpan berkas catatan untuk setiap kasus.** Catat ID kasus, tanggal, nama file, hash, setiap perintah, dan apa yang Anda lihat.
- **Catat versi.** Tuliskan nama dan versi alat yang digunakan pada setiap langkah.
- **Utamakan tetap lokal jika memungkinkan.** Alat lokal menghindari pengunggahan media pribadi ke layanan pihak ketiga.

## Alat inti sekilas

| Alat | Kegunaannya | Contoh perintah |
|---|---|---|
| ffprobe | Aliran (stream), codec, durasi, format | `ffprobe -v error -show_format -show_streams video.mp4` |
| ffmpeg | Ekstrak frame, salin audio, potong klip | lihat di bawah |
| exiftool | Metadata dan tag | `exiftool video.mp4` |
| MediaInfo | Ringkasan singkat yang mudah dibaca | buka file di aplikasi |
| Get-FileHash / sha256sum | Hash SHA-256 | `Get-FileHash video.mp4 -Algorithm SHA256` (PowerShell), `sha256sum video.mp4` (Linux/macOS) |
| VLC atau pemutar serupa | Pemutaran, tampilan frame per frame, info trek | buka salinan Anda |
| Penampil hex (hex viewer) | Memeriksa atom/box kontainer mentah secara manual | buka salinan Anda |

### Titik awal ffmpeg yang berguna

- Satu frame per detik: `ffmpeg -i in.mp4 -vf fps=1 frames/%04d.png`
- Salin trek audio tanpa pengkodean ulang: `ffmpeg -i in.mp4 -vn -acodec copy audio.aac`
- Potong klip tanpa pengkodean ulang: `ffmpeg -ss 10 -i in.mp4 -c copy clip.mp4`

Flag dan perilakunya dapat berbeda antar-build; verifikasi detail terkini dalam dokumentasi resmi ffmpeg sebelum menggunakannya pada sebuah kasus.

## Sesi pertama yang sederhana

1. Salin video ke dalam folder kasus dan hitung hash dari kedua salinan.
2. Jalankan ffprobe dan MediaInfo; catat codec, resolusi, frame rate, durasi, dan waktu pembuatan.
3. Jalankan exiftool; catat tag encoder serta kolom yang aneh atau kosong.
4. Ekstrak frame dan perhatikan tepian, pencahayaan, dan kedipan.
5. Ekstrak audio dan dengarkan perubahan suara ruangan; bandingkan dengan gerakan bibir.
6. Jika perlu, buat klip pendek tanpa pengkodean ulang untuk mempelajari satu momen berulang kali.
7. Tuliskan apa yang Anda amati, pisahkan fakta dari dugaan.

## Apa yang tidak bisa diketahui dari alat-alat ini

Metadata dapat dihapus atau dipalsukan. Waktu pembuatan pada sebuah kontainer bukanlah bukti kapan suatu adegan direkam. Kompresi dapat menyembunyikan atau meniru artefak. Ekstraksi frame tidak mengungkap siapa yang mengedit file atau mengapa. Anggap keluaran sebagai petunjuk yang perlu digabungkan dengan verifikasi sumber, bukan sebagai vonis.

## Menjaga kerapian

Beri nama frame hasil ekstraksi dengan cap waktu, simpan hash di dekat file aslinya, dan jangan pernah menimpa catatan sebelumnya — tambahkan entri bertanggal. Catatan yang baik membuat pekerjaan Anda dapat diulang dan ditinjau kembali.

## Lihat juga

- [File Video, Container & Codec](../fundamentals/video-file-basics.md)
- [Analisis Metadata & Header File](../techniques/metadata-analysis.md)
- [Menjaga Bukti: Hash & Rantai Kustodi](../fundamentals/evidence-preservation.md)
- [Melaporkan Temuan Secara Bertanggung Jawab](reporting-findings.md)
- [Deepfake & Video Sintetis](deepfakes.md)
