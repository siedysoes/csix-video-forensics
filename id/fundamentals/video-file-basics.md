# File Video, Container & Codec

Sebuah file video bukanlah satu kesatuan yang tunggal. Ia adalah **container** yang menampung beberapa **stream (aliran)**: video, audio, subtitle, dan metadata. Memahami pemisahan ini adalah langkah pertama untuk membaca petunjuk forensik, karena sebuah petunjuk bisa berada di container, di salah satu stream, atau pada cara stream itu disandikan (encoded).

## Container versus codec

Container adalah pembungkus dan sistem pengarsipannya; codec adalah metode yang digunakan untuk memampatkan gambar di dalamnya. Keduanya bukan hal yang sama. Codec yang sama dapat berada di container yang berbeda, dan satu container dapat menampung codec yang berbeda.

| Container umum | Ekstensi yang lazim |
|----------------|---------------------|
| MP4 | `.mp4`, `.m4v` |
| QuickTime | `.mov` |
| Matroska | `.mkv` |
| WebM | `.webm` |
| AVI | `.avi` |

| Codec video umum | Juga dikenal sebagai |
|------------------|----------------------|
| H.264 | AVC |
| H.265 | HEVC |
| VP9 | — |
| AV1 | — |

Sebagai contoh, sebuah file `.mp4` bisa berisi video H.264 atau video H.265. Nama file saja tidak pernah memberi tahu mana yang digunakan. Tool seperti `ffprobe` dan `exiftool` dapat melaporkan stream yang sebenarnya; verifikasi detail terkini dalam dokumentasi resmi tool, karena flag dan format keluaran berubah dari waktu ke waktu.

## Frame, keyframe, dan GOP

Video adalah rangkaian gambar diam yang disebut frame (bingkai). Untuk menghemat ruang, encoder tidak menyimpan setiap frame secara lengkap:

- **Keyframe (I-frame)** adalah gambar yang lengkap dengan sendirinya.
- **Frame prediksi (P-frame dan B-frame)** hanya menyimpan selisih terhadap frame di sekitarnya.
- Sebuah **GOP** (*group of pictures*, kelompok gambar) adalah rentetan frame di antara keyframe.

Jarak antar-keyframe dan pola frame prediksi mencerminkan pilihan saat penyandian (encoding) dan penyuntingan. Menyandikan ulang sebuah klip biasanya membangun kembali pola itu, sehingga perubahan jarak keyframe bisa menjadi *sinyal* yang berguna — namun bukan bukti pemalsuan, karena ekspor biasa juga mengubahnya.

## Sekilas ke dalam MP4

Secara konseptual, MP4 dibangun dari box (juga disebut atom). Anda tidak perlu membaca spesifikasi lengkap untuk mengenal yang umum:

| Box | Isi perkiraannya |
|-----|------------------|
| `ftyp` | Informasi kompatibilitas format |
| `moov` | Wadah bagi box-box metadata |
| `mvhd` | Waktu pembuatan/modifikasi, skala waktu, durasi |
| `tkhd` | Informasi per trek |
| `stsd` | Deskripsi sampel, termasuk codec |
| `udta` / `meta` | Metadata pengguna dan tag opsional |

Ini adalah peta konsep, bukan spesifikasi yang lengkap. Kelak Anda akan membaca box-box ini sebagai konteks, bukan sebagai vonis.

## Mengapa ini penting

Container, codec, dan struktur frame menjelaskan banyak artefak yang akan Anda temui kemudian. Hal itu juga menjelaskan mengapa format berubah ketika video diunggah ke sebuah platform. Tidak ada satu box atau pola kompresi pun yang membuktikan keaslian — gabungkan petunjuk struktural dengan pemeriksaan lainnya.

## Lihat juga

- [Analisis Metadata & Header File](../techniques/metadata-analysis.md)
- [Artefak Frame & Petunjuk Kompresi](../techniques/frame-artifacts.md)
- [Apa Itu Forensik Video Digital](what-is-video-forensics.md)
- [Toolkit Forensik Pemula](../practice/forensic-toolkit.md)
