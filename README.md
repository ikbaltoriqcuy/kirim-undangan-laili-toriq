# Kirim Undangan — Laili & Toriq

Halaman untuk mengirim undangan online pernikahan Laili & Toriq lewat WhatsApp, satu tamu per satu.

- Halaman: https://ikbaltoriqcuy.github.io/kirim-undangan-laili-toriq/
- Undangan: https://wedding-laili-toriq.vercel.app/

Repo ini publik, jadi daftar tamu (nama, nomor WhatsApp, pesan) **dienkripsi** (AES-256-GCM) di dalam
`index.html`. Halaman hanya terbuka lewat link rahasia: kuncinya ada di bagian setelah `#`, yang tidak
pernah dikirim ke server. Tanpa link itu, yang terlihat hanya layar terkunci.

Tanda "terkirim" disimpan di browser masing-masing perangkat (localStorage) dan tidak dikirim ke mana pun.

`index.html` dibuat otomatis dari file Excel daftar tamu; jangan diedit manual.
