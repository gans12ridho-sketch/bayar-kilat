# BayarKilat

Aplikasi frontend simulasi pembayaran tagihan multi-layanan, biaya kuliah/SPP, dan pengisian pulsa/paket data.

## Cara menjalankan
1. Ekstrak file ZIP.
2. Buka `index.html` menggunakan browser (Chrome/Edge/Firefox).
3. Tidak membutuhkan backend atau instalasi dependency.

## Fitur
- Dashboard dan navigasi SPA.
- Cek tagihan PLN, PDAM, Internet, dan Seminar/Event dengan data dummy.
- Simulasi pembayaran melalui Virtual Account, QRIS, dan Teller/Kasir.
- Cicilan SPP berdasarkan NIM, pemilihan beberapa cicilan, serta hitung total otomatis.
- Pulsa dan paket data untuk Telkomsel, XL, Indosat, Tri, Smartfren, dan AXIS.
- Validasi input, loading state, notifikasi, modal konfirmasi, dan bukti transaksi.
- Riwayat transaksi, pencarian, filter, hapus riwayat, dan cetak struk.
- Penyimpanan transaksi dan status cicilan menggunakan LocalStorage.
- Responsive layout dengan fokus tampilan desktop dan dukungan mobile.

## Akun login demo
- ID Pengguna: `bayarkilat`
- Password: `Kilat123`

Akun demo juga ditampilkan pada halaman login aplikasi.

## Data simulasi untuk pengujian
### PLN
- 123456789012
- 123456789013
- 123456789014
- 123456789015
- 123456789016

### PDAM
- 8765432101 — Rina Kurnia
- 8765432102 — Fajar Hidayat
- 8765432103 — Maya Sari

### Internet
- 112233445566 — Andi Pratama
- 112233445577 — Nadia Putri
- 112233445588 — Rizky Ramadhan

### Seminar
- SEM2026001 — Panitia Seminar Teknologi

### NIM SPP
- 202310001 — Ridho Bahri
- 202310002 — Nadia Putri
- 202310003 — Rizky Ramadhan

### Nomor HP untuk simulasi top up
Gunakan nomor 10–13 digit yang diawali `08`, misalnya:
- 081234567890
- 087812345678
Provider dipilih manual pada halaman Pulsa & Paket Data.

## Catatan
Seluruh pembayaran bersifat simulasi. Tidak ada koneksi ke bank, penyedia layanan, atau sistem pembayaran sungguhan. Data disimpan pada LocalStorage browser yang digunakan.
