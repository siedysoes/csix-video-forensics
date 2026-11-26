# Melaporkan Temuan Secara Bertanggung Jawab

Nilai dari pekerjaan forensik bergantung pada seberapa hati-hati Anda melaporkannya. Laporan yang baik memungkinkan orang lain mengulang langkah-langkah Anda, memahami ketidakpastian Anda, dan memutuskan apa yang didukung serta tidak didukung oleh pengamatan Anda. Artikel ini hanya untuk edukasi dan analisis yang sah.

## Struktur laporan yang jelas

Gunakan bagian-bagian ini sebagai daftar periksa (checklist):

1. **Pertanyaan** — apa tepatnya yang diminta untuk Anda periksa?
2. **Ruang lingkup dan wewenang** — file mana yang boleh Anda periksa, dan apa yang berada di luar lingkup?
3. **Daftar bukti** — nama file, ukuran, dan hash dari setiap item yang diterima.
4. **Alat** — nama alat, versi, pengaturan, dan perintah persis yang digunakan.
5. **Langkah yang dilakukan** — secara berurutan, dengan tanggal dan waktu jika relevan.
6. **Pengamatan per teknik** — metadata, frame dan kompresi, audio, pemeriksaan sumber, serta keluaran detektor jika ada.
7. **Penjelasan alternatif** — pengkodean ulang, filter platform, pencahayaan buruk, kesalahan yang jujur.
8. **Kesimpulan dengan confidence level (tingkat keyakinan)** — tinggi, sedang, rendah, atau tidak ditentukan.
9. **Keterbatasan** — apa yang tidak dapat Anda periksa atau verifikasi.
10. **Tindakan berikutnya** — siapa yang melakukan apa, dan bukti tambahan apa yang akan membantu.

## Keyakinan, bukan kepastian

Hindari "100% palsu" atau "100% asli". Forensik video jarang mendukung tingkat kepastian seperti itu.

| Tingkat | Makna |
|---|---|
| Tinggi | Beberapa sinyal independen saling mendukung, dan konteks sumber mendukung temuan tersebut |
| Sedang | Sinyal mengarah ke satu arah, tetapi konteks penting tidak ada |
| Rendah | Hanya beberapa petunjuk; penjelasan yang wajar masih mungkin |
| Tidak ditentukan | Bukti tidak cukup atau saling bertentangan |

Gunakanlah kalimat yang hati-hati: "sesuai dengan pengeditan", "menunjukkan tanda-tanda pengkodean ulang", atau "tidak dapat disimpulkan". Skor detektor hanyalah satu pengamatan, bukan vonis; catat versi alat dan verifikasi detail terkini dalam dokumentasi resmi/makalah alat tersebut karena perilaku detektor berubah.

## Tunjukkan cara kerja Anda

Lampirkan frame perwakilan atau klip pendek dan sebutkan persis dari mana mereka berasal: nama file sumber dan hash, cap waktu, serta perintah atau pengaturan ekstraksi. Beri label gambar sebagai *turunan dari* bukti, bukan sebagai bukti asli. Biarkan file asli tanpa perubahan.

## Privasi dan keadilan

- Kaburkan atau potong orang-orang di latar sebelum membagikan gambar; jangan memuat data pribadi tanpa keperluan.
- Hilangkan atau tutup nama, alamat, dan detail akun yang tidak diperlukan untuk temuan tersebut.
- Jangan menuduh seseorang hanya berdasarkan heuristik. Heuristik bisa salah, dan konsekuensinya serius.
- Pisahkan apa yang Anda amati dari apa yang Anda simpulkan, dan sebutkan siapa lain yang mungkin menafsirkannya berbeda.

## Contoh kalimat

> "Ekstraksi frame pada 00:12 menunjukkan tepian yang melebur di sekitar rambut subjek; ini sesuai dengan pengeditan, tetapi juga dapat diakibatkan oleh kompresi berat. Metadata menunjukkan pengkodean ulang. Keyakinan: rendah. Penjelasan alternatif: file tersebut diekspor oleh platform media sosial. Tindakan berikutnya: minta unggahan aslinya."

## Lihat juga

- [Menjaga Bukti: Hash & Rantai Kustodi](../fundamentals/evidence-preservation.md)
- [Palsu vs Asli: Apa yang Bisa Kita Cek](../fundamentals/fake-vs-real-overview.md)
- [Toolkit Forensik Pemula](forensic-toolkit.md)
- [Karier, Etika & Batas Hukum](careers-ethics.md)
- [Deepfake & Video Sintetis](deepfakes.md)
