# Konsistensi Audio & Video

> **Ruang lingkup:** artikel ini hanya untuk edukasi dan analisis yang sah.
> Kerjalah dengan file yang Anda miliki atau yang boleh Anda periksa. Pemeriksaan
> audio memberi Anda **sinyal**, bukan bukti, dan encode ulang platform bisa
> mengubah kedua stream.

File video biasanya membawa stream (aliran data) audio dan video yang terpisah.
Keduanya dimaksudkan untuk menggambarkan peristiwa yang sama, sehingga
ketidaksesuaian di antara keduanya bisa menjadi petunjuk yang berguna. Namun,
ketidaksesuaian itu juga bisa sepenuhnya wajar — dubbing, voice-over, dan
peralatan rekam murah semuanya menghasilkan efek yang menyerupai pemalsuan.

## Yang perlu diperiksa

| Pemeriksaan | Sinyal yang dicatat |
|---|---|
| Sinkronisasi bibir (lip sync) | Gerakan mulut yang secara konsisten mendahului atau terlambat dari suara. |
| Room tone (suara ruangan) / noise floor (lantai bising) | Perubahan mendadak pada desis atau dengung latar di sebuah potongan. |
| Gema dan reverb (reverberasi) | Suara yang berubah dari kering menjadi luas, atau gema yang mengabaikan adegan baru. |
| Peristiwa latar | Sirene, tepuk tangan, atau percakapan di dekat lokasi yang seharusnya cocok dengan gambar, tetapi tidak. |
| Keselarasan potongan (cut) | Suntingan audio dan video yang tidak terjadi pada momen yang sama. |
| Properti stream | Perubahan laju sampel, bitrate, atau codec, termasuk trek senyap yang tidak terduga. |
| Bentuk waveform | Lonjakan level yang mendadak, celah datar, atau diskontinuitas yang tiba-tiba. |

## Alur kerja ramah pemula

1. Jaga file asli dan kerjalah pada salinan.
2. Periksa properti stream dengan alat seperti `ffprobe`; catat codec, laju
   sampel, kanal, dan bitrate untuk setiap stream.
3. Ekstrak audio dan **dengarkan dengan headphone** dari awal sampai akhir. Buat
   catatan bertimecode; telinga Anda menangkap masalah kesinambungan yang tidak
   terlihat pada grafik.
4. Periksa tampilan waveform untuk mencari lonjakan, celah, atau suntingan di
   dekat momen yang mencurigakan.
5. Tonton ulang bagian pendek dengan mata dan telinga bersama-sama, fokus pada
   potongan dan suara latar.

Perintah alat, kolom keluaran, dan fitur penampil berubah antarversi.
**Periksa detail terkini di dokumentasi resmi alat** sebelum menggunakan
perintah tertentu. Tidak ada alat ekstraksi atau pemutar yang akurat secara
universal.

## Alasan wajar atas ketidaksesuaian

- Voice-over dan dubbing memang disengaja dan umum.
- Mikrofon yang berbeda atau sambungan nirkabel bisa mengubah bising dan reverb.
- Peralatan buruk bisa memunculkan clipping, dengung, atau dropouts.
- Gain otomatis (auto gain), penekanan bising (noise suppression), dan kompresi
  mengubah level dari waktu ke waktu.
- Platform medsos bisa meng-encode ulang, mengubah laju sampel, atau
  menormalkan audio secara terpisah dari video.
- Klip yang dirakit dari beberapa sumber bisa saja memuat campuran room tone
  secara sah.

## Tetap bersikap terukur

Satu ketidaksesuaian adalah pertanyaan, bukan kesimpulan. Carilah beberapa
petunjuk yang mengarah ke arah yang sama, lalu cek silang dengan [Verifikasi Sumber & Pencarian Terbalik](source-verification.md) dan pendekatan yang lebih luas dalam [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md). Catat versi dan pengaturan alat, dan
jelaskan *apa yang Anda amati* alih-alih menyatakan bahwa video telah disunting.
Jika Anda berencana membagikan temuan, ikuti [Melaporkan Temuan Secara Bertanggung Jawab](../practice/reporting-findings.md).

## Lihat juga

- [File Video, Container & Codec](../fundamentals/video-file-basics.md)
- [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md)
- [Verifikasi Sumber & Pencarian Terbalik](source-verification.md)
- [Melaporkan Temuan Secara Bertanggung Jawab](../practice/reporting-findings.md)
