# Menjaga Bukti: Hash & Rantai Kustodi

Aturan pertama dalam forensik video adalah melindungi bukti sebelum Anda mempelajari apa pun darinya. Pelestarian berarti menyimpan berkas asli persis seperti saat diterima dan mencatat cukup banyak konteks sehingga orang lain dapat menelusuri kembali langkah-langkah Anda. Ini adalah landasan bagi setiap pemeriksaan berikutnya.

## Kerjakan pada salinan, jangan pernah pada berkas asli

Buatlah salinan kerja dan lakukan seluruh pemeriksaan pada salinan itu. Simpan berkas asli bersifat read-only (hanya-baca) jika memungkinkan. Bahkan membuka berkas di beberapa editor dapat mengubah tanggal atau menulis ulang strukturnya, jadi perlakukan berkas asli sebagai sesuatu yang tidak boleh disentuh. Simpan catatan Anda di samping salinan agar konteksnya ikut bersamanya.

## Apa yang dilakukan hash — dan apa yang tidak

Hash kriptografis seperti **SHA-256** mengubah byte-byte persis sebuah berkas menjadi nilai pendek dengan panjang tetap, misalnya `e3b0c442…`. Ubah satu byte saja dan Anda akan mendapatkan hash yang benar-benar berbeda. Hal itu menjadikan hash sebagai sidik jari dari byte-byte tersebut:

- Hash memungkinkan Anda membuktikan bahwa salinan kerja Anda masih sama dengan berkas asli.
- Hash mendeteksi perubahan pada berkas setelahnya.

Hash **tidak** membuktikan keaslian. Berkas palsu di-hash dengan sama andalnya seperti berkas asli. Hash menjawab pertanyaan "apakah byte-byte ini identik?" — bukan "apakah video ini benar?" Tidak ada satu tes pun, termasuk hashing, yang membuktikan keaslian.

## Perintah hash yang umum

| Platform | Perintah |
|----------|----------|
| PowerShell (Windows) | `Get-FileHash -Algorithm SHA256 file.mp4` |
| Linux / macOS | `sha256sum file.mp4` |
| Windows (certutil) | `certutil -hashfile file.mp4 SHA256` |

Perintah-perintah ini hanya contoh, bukan jaminan: sintaks dan keluaran bawaan berbeda menurut versi — sebaiknya verifikasi detail terkini dalam dokumentasi resmi tool sebelum mencantumkan perintah dalam laporan.

## Rantai kustodi (chain of custody)

Rantai kustodi (*chain of custody*) adalah catatan tertulis tentang riwayat bukti. Catatlah:

- **Dari mana** berkas itu berasal dan **kapan** Anda menerimanya.
- **Siapa** yang memperolehnya dan **siapa** yang menangannya.
- **Tool dan versi mana** yang Anda gunakan.
- **Setiap tindakan** yang dilakukan, secara berurutan, beserta cap waktunya (timestamp).

Tujuannya adalah agar orang lain dapat mengikuti catatan itu dan mereproduksi pekerjaan Anda. Celah dalam rantai kustodi melemahkan kepercayaan terhadap temuan, meskipun analisisnya dilakukan dengan saksama.

## Menyimpan catatan bersama salinan

Simpan sebuah file teks sederhana di samping salinan kerja yang berisi hash berkas asli, rincian sumber, tool yang digunakan, dan pengamatan Anda. Perbaruilah catatan itu sambil berjalan, bukan menyusunnya kembali belakangan. Kebiasaan ini, dipadukan dengan bahasa yang hati-hati, menjaga laporan tetap jujur.

Gunakan keterampilan ini hanya pada media yang Anda miliki atau yang diizinkan untuk Anda analisis. Proses hukum memerlukan laboratorium terakreditasi dan prosedur terdokumentasi; catatan Anda adalah catatan belajar, bukan bukti dengan sendirinya.

## Lihat juga

- [Apa Itu Forensik Video Digital](what-is-video-forensics.md)
- [Analisis Metadata & Header File](../techniques/metadata-analysis.md)
- [Toolkit Forensik Pemula](../practice/forensic-toolkit.md)
- [Melaporkan Temuan Secara Bertanggung Jawab](../practice/reporting-findings.md)
