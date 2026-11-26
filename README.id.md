# csix-video-forensics

![csix-video-forensics banner](assets/banner.png)

**Basis belajar forensik video digital gratis dua bahasa (EN/ID) — cara mengecek apakah video palsu atau asli lewat metadata, hash, artefak kompresi, konsistensi audio, dan verifikasi sumber.**

[![CI](https://github.com/siedysoes/csix-video-forensics/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-video-forensics/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-video-forensics/)
[![Digital forensics](https://img.shields.io/badge/Digital%20forensics-22d3ee)](https://en.wikipedia.org/wiki/Digital_forensics)

`csix-video-forensics` adalah basis pengetahuan terstruktur dan ramah pemula
untuk memeriksa video digital: isi sebenarnya dari file video, jejak yang
ditinggalkan penyuntingan dan encode ulang, cara memverifikasi kemunculan
pertama sebuah klip, dan bagaimana media sintetis (deepfake) mengubah medan
ini. Artikel pendek, praktis, dan saling terhubung dalam English dan Bahasa
Indonesia.

> ⚠️ **Batas penting.** Tidak ada satu pemeriksaan pun yang bisa membuktikan
> sebuah video asli. Metadata bisa dihapus atau dipalsukan, platform medsos
> meng-encode ulang unggahan, dan alat deteksi deepfake berubah cepat serta
> bisa salah. Perlakukan setiap temuan sebagai *sinyal*, gabungkan beberapa
> teknik, dan verifikasi ke sumber asli atau pemeriksa berkualifikasi. Situs
> ini hanya untuk edukasi dan analisis yang sah — periksa media yang Anda
> miliki atau yang boleh Anda periksa. Selalu cek perintah dan kemampuan alat
> di dokumentasi resminya.

> 🌐 **Baca di web:** **https://siedysoes.github.io/csix-video-forensics/**

## Isi

### Fundamental (4 artikel)

| Artikel | Yang akan Anda pelajari |
|---------|-------------------------|
| [Apa Itu Forensik Video Digital](id/fundamentals/what-is-video-forensics.md) | Ruang lingkup, kasus penggunaan, apa yang dilakukan pemeriksa |
| [File Video, Container & Codec](id/fundamentals/video-file-basics.md) | MP4/MOV/MKV/WebM, H.264/H.265/AV1, frame, keyframe, GOP |
| [Palsu vs Asli: Apa yang Bisa Kita Cek](id/fundamentals/fake-vs-real-overview.md) | Sinyal vs bukti, mitos umum, alur kerja berlapis |
| [Menjaga Bukti: Hash & Rantai Kustodi](id/fundamentals/evidence-preservation.md) | SHA-256, bekerja pada salinan, mendokumentasi tiap langkah |

### Teknik Analisis (5 artikel)

| Artikel | Yang akan Anda pelajari |
|---------|-------------------------|
| [Analisis Metadata & Header File](id/techniques/metadata-analysis.md) | Atom container, waktu pembuatan, tag encoder, dasar exiftool/ffprobe |
| [Error Level Analysis (ELA)](id/techniques/error-level-analysis.md) | Perbedaan kompresi ulang, apa yang bisa dan tidak bisa ditunjukkan ELA |
| [Artefak Frame & Petunjuk Kompresi](id/techniques/frame-artifacts.md) | Blocking, banding, ghosting, pola keyframe, jejak suntingan |
| [Konsistensi Audio & Video](id/techniques/audio-video-consistency.md) | Sinkronisasi bibir, room tone, diskontinuitas, pemeriksaan waveform |
| [Verifikasi Sumber & Pencarian Terbalik](id/techniques/source-verification.md) | Menemukan salinan terawal, pencarian terbalik, menguatkan konteks |

### Praktik Dunia Nyata (4 artikel)

| Artikel | Yang akan Anda pelajari |
|---------|-------------------------|
| [Deepfake & Video Sintetis](id/practice/deepfakes.md) | Face swap, lip sync, video generatif, dan batas deteksi |
| [Toolkit Forensik Pemula](id/practice/forensic-toolkit.md) | ffmpeg, ffprobe, exiftool, hash, viewer — gratis dan lokal |
| [Melaporkan Temuan Secara Bertanggung Jawab](id/practice/reporting-findings.md) | Catatan terstruktur, tingkat keyakinan, hindari klaim berlebihan |
| [Karier, Etika & Batas Hukum](id/practice/careers-ethics.md) | Tempat kerja pemeriksa, privasi, persetujuan, standar pembuktian |

Setiap artikel tersedia dalam **English** (`en/`) dan **Bahasa Indonesia** (`id/`).

## Baca di web

Situsnya adalah aplikasi statis satu halaman (tanpa server, tanpa pelacakan)
yang dijalankan GitHub Pages — merender file Markdown dari repo ini secara langsung:

- 🌐 **https://siedysoes.github.io/csix-video-forensics/**
- Tombol ganti bahasa **EN ↔ ID** di bar atas
- Kotak pencarian memfilter topik saat Anda mengetik
- Link di dalam artikel navigasi tanpa reload halaman

## Struktur repositori

```
csix-video-forensics/
├── index.html        # cangkang aplikasi web
├── app.js            # router + pencarian + ganti bahasa
├── style.css         # tema gelap
├── topics.json       # manifest topik (judul + jalur, EN/ID)
├── assets/           # banner
├── en/               # artikel English
│   ├── fundamentals/
│   ├── techniques/
│   └── practice/
├── id/               # artikel Indonesia
│   ├── fundamentals/
│   ├── techniques/
│   └── practice/
└── .github/workflows # CI: validasi link + manifest
```

## Berkontribusi

1. Fork, lalu tambah/ubah Markdown di `en/` (dan terjemahkan di `id/`).
2. Daftarkan topik baru di `topics.json` (kedua bahasa).
3. Buka pull request — CI memastikan semua link dan entri manifest valid.

Gaya artikel: Markdown murni, tanpa front matter, baris pertama `# Judul`,
diakhiri satu bagian `## Lihat juga` berisi link relatif.

## Bahasa

- [English](README.md)
- Bahasa Indonesia (file ini)

## Lisensi

MIT — lihat [LICENSE](LICENSE). Konten bebas dipelajari, dibagikan, dan
diadaptasi dengan atribusi. Jaga etika analisis: hanya periksa media yang Anda
miliki atau yang boleh Anda periksa, dan jangan menyajikan heuristik sebagai
bukti pasti.
