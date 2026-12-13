# Kasir_FaraCreative_AutoResponStock

Repo **[5/5]** dari ekosistem Kasir Fara Creative — status **stok ready/habis** tiap cabang, dibaca bot **AutoChat FC** (auto-respon WhatsApp) untuk jawab pertanyaan pelanggan soal ketersediaan produk.

## Isi repo ini
File `stok-<idCabang>.json` satu per cabang, berisi daftar produk beserta status ready/habis. Diupdate dari aplikasi lewat fitur "Ekspor Stok" (bisa manual, atau otomatis terjadwal tiap 10–120 menit tergantung ada perubahan atau tidak).

## Siapa yang nulis, siapa yang baca
| | Siapa | Caranya |
|---|---|---|
| **Nulis** (upload status stok) | Aplikasi, dari HP Owner (manual atau otomatis via jadwal) | Token yang sejak 2026-12-14 punya **nilai default bawaan** di aplikasi (bisa diganti di Pengaturan) |
| **Baca** | Bot **AutoChat FC** | Lewat URL publik `raw.githubusercontent.com/...` — **TANPA token**, tanpa lewat GitHub API |

## Kenapa repo ini wajib publik
Bot AutoChat FC membaca file di sini langsung lewat URL publik, bukan lewat API/token — jadi repo **harus publik** supaya bot bisa akses datanya.

## Project terkait
- Source code aplikasi: [Kasir_FaraCreative](https://github.com/FaraCrea/Kasir_FaraCreative) (privat) — lihat `CLAUDE.md` di situ untuk peta lengkap 5 repo yang dipakai ekosistem ini.
- Bot AutoChat FC: project terpisah, baca repo ini untuk jawab pertanyaan stok di WhatsApp.
