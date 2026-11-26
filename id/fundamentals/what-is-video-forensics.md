# Apa Itu Forensik Video Digital

Forensik video digital adalah penerapan forensik digital pada video: menjaga berkas tetap utuh, memeriksa struktur dan isinya, serta menafsirkan apa yang mungkin dimaksud oleh bukti tersebut — sambil mendokumentasikan dengan saksama bagaimana setiap kesimpulan diperoleh. Ini lebih sedikit soal satu "tes ajaib" dan lebih banyak soal membangun gambaran yang dapat dipertanggungjawabkan dari beberapa petunjuk kecil.

## Apa yang sebenarnya dilakukan pemeriksa

Alur kerja forensik mengulangi empat kebiasaan di setiap tahap:

1. **Jaga (preserve).** Simpan berkas asli apa adanya dan catat byte-byte persisnya.
2. **Periksa (examine).** Telusuri container, metadata, frame, dan audio.
3. **Tafsirkan (interpret).** Tanyakan apa yang mungkin dimaksud oleh setiap pengamatan — dan apa yang tidak bisa.
4. **Dokumentasikan (document).** Catat tool, versi, langkah, dan penalaran agar orang lain dapat mengulang pekerjaan tersebut.

Perhatikan bahwa penafsiran dilakukan dengan sengaja hati-hati. Sebuah temuan adalah *sinyal* yang mengarahkan pertanyaan berikutnya, bukan vonis. **Tidak ada satu tes pun yang membuktikan bahwa sebuah video asli, dan tidak ada satu keanehan pun yang membuktikan bahwa video itu palsu.** Beberapa sinyal independen yang saling mendukung lebih berguna daripada satu petunjuk yang dramatis.

## Di mana keterampilan ini digunakan

| Konteks | Pertanyaan yang umum |
|---------|----------------------|
| Provenance (asal-usul) dan keaslian | Di mana klip ini pertama kali muncul, dan apakah ia berubah sejak saat itu? |
| Investigasi insiden | Apa yang ditunjukkan rekaman itu, dan kira-kira kapan? |
| Jurnalisme dan pengecekan fakta | Apakah klip ini cocok dengan catatan independen lainnya? |
| Sengketa asuransi dan hukum | Apakah rekaman itu konsisten dengan peristiwa yang diklaim? |
| Kepercayaan dan keselamatan (trust and safety) | Apakah media ini mungkin sintetis atau menyesatkan? |

Semua ini adalah penggunaan yang sah dan telah diizinkan. Situs ini mengajarkan Anda untuk memeriksa media yang Anda miliki atau yang jelas-jelas Anda izinkan untuk diselidiki. Situs ini tidak membahas cara menyembunyikan suntingan, melewati detektor, atau menyesatkan penonton.

## Cara berpikir berlapis

Pemula sering langsung melompat ke pertanyaan "apakah ini palsu?" Urutan yang lebih baik adalah: jaga berkas asli dan buat hash-nya, periksa container dan metadata, lalu cek petunjuk pada tingkat frame dan audio, lalu verifikasi sumber dan provenance (asal-usul), dan terakhir tuliskan temuan dengan tingkat keyakinan yang dinyatakan secara eksplisit. Setiap artikel berikutnya di situs ini adalah satu anak tangga dari tangga tersebut.

## Batasan yang harus Anda sampaikan terus terang

Metadata dapat dihapus atau dipalsukan. Platform media sosial menyandikan ulang (re-encode) unggahan, yang mengubah pola kompresi. Penyuntingan biasa dapat menciptakan artefak yang terlihat mencurigakan. Detektor deepfake berubah cepat dan bisa salah — verifikasi detail terkini dalam dokumentasi resmi tool sebelum mempercayai skor detektor apa pun. Perlakukan setiap hasil sebagai sinyal yang perlu dikonfirmasi, bukan sebagai bukti.

Untuk keperluan hukum atau pembuktian, kesimpulan harus berasal dari laboratorium terakreditasi yang mengikuti prosedur terdokumentasi dan tervalidasi. Analisis amatir yang dilakukan dengan saksama adalah sarana belajar, bukan bukti.

## Lihat juga

- [File Video, Container & Codec](video-file-basics.md)
- [Palsu vs Asli: Apa yang Bisa Kita Cek](fake-vs-real-overview.md)
- [Menjaga Bukti: Hash & Rantai Kustodi](evidence-preservation.md)
- [Karier, Etika & Batas Hukum](../practice/careers-ethics.md)
