# DevSecOps Praktikum — SDI Minggu 11

**Mahasiswa:** Paulus Firal Ohoiwutun  
**NIM:** 2314000004

Praktikum ini memverifikasi pemuatan dan rotasi secret saat runtime, hardening
container, inventaris SBOM, pemindaian kerentanan image, dan keputusan policy gate.
Ini adalah lingkungan pembelajaran lokal; jangan gunakan untuk production.

## Hasil terverifikasi

- 21 tes Python lulus; Docker build juga menjalankan tes aplikasi.
- Akses autentikasi dan rotasi key diverifikasi tanpa menampilkan nilai key.
- Container berjalan sebagai UID 10001, root filesystem read-only, semua
  capabilities di-drop, dan `no-new-privileges` aktif. Penulisan ke `/app`
  ditolak; `/tmp` sementara tersedia melalui tmpfs.
- SBOM CycloneDX memuat 89 komponen dan terikat ke report pemindaian lewat
  metadata kandidat serta hash arsip.
- **Gate aktual: BLOCK** — 51 temuan HIGH dan 0 CRITICAL pada waktu scan.
  Kandidat tidak disetujui untuk promosi; hasil scan dan temuan disertakan apa
  adanya, tanpa mengubah report untuk mengejar PASS.

## Menjalankan ulang

Gunakan Python 3.12, Docker Desktop Linux engine aktif, serta Linux/WSL dengan
integrasi Docker. Dari direktori repositori jalankan perintah satu per satu:

```text
python -m unittest -v test_app test_security test_policy test_scan_state
python security_lab.py prepare
python security_lab.py build
python security_lab.py up
python security_lab.py check
python security_lab.py rotate
python security_lab.py check
python security_lab.py scan
python security_lab.py gate
```

Fixture di `fixtures/` hanya data latihan policy, bukan hasil scan. Scan baru
menggantikan evidence scan sebelumnya. Jangan unggah `.secrets/`, `.runtime/`,
arsip `image.tar`, atau cache scanner.

## Isi repositori

- Source aplikasi, Dockerfile, Compose, skrip security lab, tests, dan fixtures.
- Bukti JSON runtime, rotasi, metadata build, SBOM, scan, serta gate di `evidence/`.
- Laporan praktikum di `submission/`.

Hasil gate bergantung pada versi base image dan database scanner; hasil historis
ini tidak menggantikan pemindaian ulang pada kandidat baru.
