<p align="center"> <img src="https://raw.githubusercontent.com/Donasi-DonDu/.github/main/profile/dondu-icon.svg" alt="Logo DonDu" width="180"> </p> <h1 align="center">DonDu</h1> <p align="center"><strong>Platform donasi uang dan barang dalam satu sistem.</strong></p>

DonDu adalah platform donasi berbasis web yang menjadikan donasi barang sebagai bagian utama alur, bukan sekadar catatan tambahan pada campaign. Penggalang dapat merinci barang yang dibutuhkan, dan pendonasi tahu apa, berapa, dalam kondisi apa, serta ke mana bantuan diserahkan.

> **Status:** MVP untuk demonstrasi dan pengujian konsep. Data bersifat simulasi dan pembayaran tidak memproses transaksi nyata.

## Fitur dalam Cakupan MVP

| Fitur | Keterangan |
|---|---|
| Donasi uang | Pemilihan nominal, simulasi pembayaran, status, dan riwayat |
| Donasi barang | Pemilihan kebutuhan, jumlah, lokasi penyerahan, dan status penerimaan |
| Kebutuhan terstruktur | Spesifikasi, kondisi yang diterima, target, dan progress tiap barang |
| Posko penyerahan | Posko utama dan lokasi khusus campaign |
| Tanya jawab | Pertanyaan pendonasi dan jawaban penggalang pada campaign |
| Verifikasi | Pemeriksaan penggalang dana dan campaign oleh Admin |
| Transparansi | Pencairan dana serta laporan penggunaan dan penyaluran |
| Fitur pendukung | Bookmark, notifikasi, dan pengaturan platform |

## Peran Pengguna

| Peran | Yang dapat dilakukan |
|---|---|
| **Pendonasi** | Menjelajahi campaign, berdonasi uang atau barang, bertanya, dan melihat riwayat |
| **Penggalang Dana** | Mengajukan verifikasi, mengelola campaign dan kebutuhan, memantau donasi, mencairkan dana, dan melapor |
| **Admin** | Memverifikasi penggalang, campaign, dan pencairan serta memantau aktivitas platform |

## Alur Utama

```mermaid
flowchart LR
    A[Pengajuan penggalang] --> B[Verifikasi Admin]
    B --> C[Buat campaign dan kebutuhan]
    C --> D[Review Admin]
    D --> E[Campaign aktif]
    E --> F[Donasi uang]
    E --> G[Donasi barang]
    F --> H[Pencairan dan laporan]
    G --> I[Penerimaan dan progress]
    I --> H
```

## Teknologi

| Bagian | Teknologi |
|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4 |
| Backend | Laravel 12, PHP 8.3, REST API |
| Autentikasi | Laravel Sanctum |
| Database | PostgreSQL (Supabase); MySQL untuk pengujian lokal |
| Desain | Figma |

## Repository

| Repository |
|---|
| `api-dondu` |
| `cms-dondu` |

Dikembangkan oleh **Kelompok 2**, program magang **PT Humma Teknologi Indonesia**.
