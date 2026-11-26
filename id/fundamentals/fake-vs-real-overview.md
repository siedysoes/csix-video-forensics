# Palsu vs Asli: Apa yang Bisa Kita Cek

"Apakah video ini palsu?" adalah pertanyaan yang menggoda, tetapi forensik jarang memberikan jawaban ya atau tidak yang sederhana. Yang benar-benar bisa kita lakukan adalah mengumpulkan pengamatan, menimbang seberapa mengejutkan masing-masing, dan melaporkan temuan dengan tingkat keyakinan. **Tidak ada satu tes pun yang membuktikan keaslian, dan setiap temuan adalah sinyal, bukan bukti.**

## Apa yang bisa dimaksud dengan "palsu"

Sebelum memeriksa apa pun, perjelas klaim yang ingin diuji. Sebuah klip bisa jadi sepenuhnya sintetis, disunting agar konteksnya hilang, diunggah ulang dengan tanggal baru, diambil dari peristiwa lain, atau sekadar disalahpahami. Setiap klaim memerlukan pemeriksaan yang berbeda. Laporan yang jujur menyebutkan klaim mana yang diuji — bukan sekadar "asli" atau "palsu".

## Sinyal-sinyal yang bisa kita cek

| Area | Contoh pertanyaan |
|------|-------------------|
| Container dan metadata | Apakah waktu pembuatan, tag encoder, dan format masuk akal? |
| Frame dan kompresi | Apakah pola keyframe atau artefak menunjukkan penyandian ulang? |
| Audio | Apakah gerakan bibir, suara latar ruangan (room tone), dan bentuk gelombang (waveform) saling cocok? |
| Sumber dan provenance (asal-usul) | Di mana salinan paling awal, dan konteks apa yang menyertainya? |
| Petunjuk media sintetis | Apakah wajah atau gerakan menunjukkan tanda-tanda hasil generasi? |

Setiap baris adalah titik awal. Sebuah ketidaksesuaian itu menarik, bukan vonis.

## Mengapa sinyal bisa menyesatkan

- **Metadata dapat dihapus atau dipalsukan.** Ketiadaannya hampir tidak membuktikan apa pun, dan keberadaannya mudah dipalsukan.
- **Platform menyandikan ulang unggahan.** Artefak kompresi bisa muncul dari unggahan biasa, bukan dari penyuntingan.
- **Artefak muncul secara alami.** Pencahayaan, kamera murah, dan GOP yang panjang menciptakan pola yang menyerupai pemalsuan.
- **Detektor bisa salah.** Tool deteksi deepfake berubah cepat dan bisa keliru pada rekaman biasa; verifikasi detail terkini dalam dokumentasi resmi tool sebelum mengutip skornya.

Karena itu, satu petunjuk yang tampak kuat seharusnya mendorong Anda mencari petunjuk lain, bukan langsung mengambil kesimpulan.

## Alur kerja berlapis

1. **Jaga** berkas asli dan buat hash-nya sebelum menyentuh apa pun.
2. **Periksa** container dan metadata pada salinan kerja.
3. **Cek** konsistensi tingkat frame dan audio.
4. **Verifikasi** sumber melalui pencarian terbalik (reverse search) dan catatan pendukung.
5. **Dokumentasikan** temuan dengan tingkat keyakinan dan batasan yang dinyatakan eksplisit.

Artikel-artikel berikutnya membahas setiap langkah lebih lanjut. Jaga urutannya: pelestarian di awal, klaim di akhir.

## Mitos yang sebaiknya ditinggalkan

"Tidak ada metadata, jadi video itu palsu." Salah — banyak platform yang menghapusnya. "Analisis *error-level* (ELA) membuktikan ada penyuntingan." Salah — analisis itu hanya memberi petunjuk adanya kompresi ulang. "Detektor mengatakan 99%, jadi perkara selesai." Salah — tool berubah dan bisa salah.

Berlatihlah hanya pada media yang Anda miliki atau yang diizinkan untuk Anda analisis, dan ingatlah bahwa kerja pembuktian hukum menjadi wewenang laboratorium terakreditasi dengan prosedur terdokumentasi.

## Lihat juga

- [Apa Itu Forensik Video Digital](what-is-video-forensics.md)
- [Menjaga Bukti: Hash & Rantai Kustodi](evidence-preservation.md)
- [Analisis Metadata & Header File](../techniques/metadata-analysis.md)
- [Deepfake & Video Sintetis](../practice/deepfakes.md)
- [Melaporkan Temuan Secara Bertanggung Jawab](../practice/reporting-findings.md)
