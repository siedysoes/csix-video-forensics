# Analisis Metadata & Header File

> **Ruang lingkup:** artikel ini hanya untuk edukasi dan analisis yang sah.
> Periksalah file yang Anda miliki atau yang boleh Anda periksa. Metadata
> memberi Anda **sinyal**, bukan bukti, dan maknanya sangat bergantung pada
> bagaimana file itu diekspor, di-encode ulang, dan diunggah.

Container seperti MP4 dan MOV menyimpan informasi deskriptif tentang media di
dalamnya. Membaca informasi itu biasanya menjadi langkah pertama tercepat dalam
alur kerja pemula: informasi ini bisa menunjukkan klaim mana yang masuk akal
dan mana yang perlu dilihat lebih dekat dengan teknik lain.

## Apa itu metadata (dan apa bukan)

Sebuah container menyimpan metadata dalam kolom-kolom terstruktur. Beberapa
menggambarkan file itu sendiri (durasi, stream, codec); yang lain menggambarkan
asal yang *diklaim*, seperti perangkat, perangkat lunak, judul, atau waktu
pembuatan. Kolom-kolom ini hanyalah teks yang ditulis oleh program terakhir yang
menyimpan file. Kolom-kolom itu bisa ditiru, dibiarkan pada nilai bawaan,
dihapus, atau sengaja dipalsukan.

**Tidak adanya metadata bukanlah bukti pemalsuan.** Banyak editor dan platform
medsos menghapus atau mengganti tag saat ekspor atau unggah. Sekumpulan tag yang
terlihat bersih mungkin lebih banyak mengatakan tentang alat terakhir yang
memproses file daripada tentang kamera yang merekamnya.

## Box MP4 (atom) yang berguna untuk diperiksa

| Box / atom | Isi yang biasanya ada | Pertanyaan pemula |
|---|---|---|
| `ftyp` | Informasi merek (brand) dan kompatibilitas | Apakah merek yang dinyatakan cocok dengan aplikasi atau perangkat yang diklaim? |
| `moov` → `mvhd` | Waktu pembuatan/modifikasi, timescale, durasi | Apakah waktunya cocok dengan cerita dan selaras dengan salinan lain? |
| `moov` → `tkhd` | Informasi per trek untuk video, audio, subtitle | Apakah durasi dan ID trek saling cocok? |
| `stsd` | Deskripsi codec untuk tiap trek | Apakah codec-nya cocok dengan apa yang dihasilkan kamera yang diklaim? |
| `udta` / `meta`, XMP | Tag opsional: perangkat lunak encoder, perangkat, judul, komentar | Ada nama perangkat lunak yang tidak terduga atau perangkat yang bertentangan? |

Tidak setiap file memuat semua kolom. Jika susunan box-nya belum akrab, mulailah
dengan [File Video, Container & Codec](../fundamentals/video-file-basics.md).

## Alur kerja sederhana

1. Kerjalah pada **salinan**. Catat hash file asli sebelum membuka apa pun.
2. Ambil daftar tag secara luas (misalnya dengan `exiftool`).
3. Ambil detail format dan stream (misalnya `ffprobe -show_format
   -show_streams`).
4. Cek silang dengan pembaca kedua seperti MediaInfo; alat yang berbeda
   menampilkan kolom yang berbeda pula.
5. Untuk struktur box mentah, editor hex bisa menunjukkan atom secara langsung.
   Ini sudah lanjutan — teliti apa yang Anda lihat dengan hati-hati.
6. Bandingkan tag dengan kamera, aplikasi, atau asal yang diklaim **dan** dengan
   bukti independen.

Perintah, flag, dan kolom keluaran alat berubah antarversi. **Periksa detail
terkini di dokumentasi resmi alat** sebelum bergantung pada perintah tertentu,
dan jangan pernah menganggap satu alat pasti akurat dalam semua kasus.

## Mencatat hasil secara bertanggung jawab

- Sebuah timestamp adalah petunjuk: bisa berasal dari jam perangkat, nilai
  bawaan aplikasi, atau nilai yang disalin dari file lain.
- Unggahan ke platform medsos biasanya menulis ulang metadata, sehingga salinan
  yang diunduh sering menggambarkan pemrosesan platform tersebut.
- Kesesuaian antar-tag meyakinkan, tetapi bukan bukti; ketidaksesuaian adalah
  petunjuk, bukan vonis.
- Catat versi dan pengaturan alat agar orang lain bisa mengulang pemeriksaan.
  Jika Anda berencana melaporkan sesuatu, ikuti batasan dalam [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md) dan lindungi file asli dengan [Menjaga Bukti: Hash & Rantai Kustodi](../fundamentals/evidence-preservation.md).

## Lihat juga

- [File Video, Container & Codec](../fundamentals/video-file-basics.md)
- [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md)
- [Menjaga Bukti: Hash & Rantai Kustodi](../fundamentals/evidence-preservation.md)
- [Error Level Analysis (ELA)](error-level-analysis.md)
