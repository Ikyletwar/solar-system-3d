# Simulasi 3D Tata Surya Interaktif

Tata surya 3D yang bisa dijelajahi di browser: orbit planet, rotasi, kemiringan sumbu, tekstur permukaan, dan kontrol kecepatan waktu. Dibangun dengan three.js.

**Demo langsung:** https://ikyletwar.github.io/solar-system-3d/

## Fitur

- **Orbit & rotasi nyata** — tiap planet bergerak pada periode orbit dan rotasi sesuai data astronomi (relatif, sudah diskalakan supaya terlihat).
- **Tekstur planet** dari `threex.planets` (CDN jsDelivr) beserta cincin Saturnus.
- **Kontrol waktu** — slider kecepatan, tombol play/pause, tombol reset kamera.
- **Panel info** — klik planet untuk melihat diameter, jarak dari Matahari, periode orbit, periode rotasi, dan kemiringan sumbu.
- **Layer toggle** — tampilkan/sembunyikan label nama planet dan garis orbit.
- **Kamera orbit** — drag untuk memutar, scroll untuk zoom (OrbitControls).
- **Skala visual** dengan badge skala di pojok supaya ukuran relatif tetap terbaca.

## Cara pakai

1. Buka demo. Simulasi langsung berjalan.
2. Geser mouse untuk memutar sudut pandang, scroll untuk zoom.
3. Klik planet mana pun untuk membuka kartu informasinya.
4. Atur kecepatan waktu lewat slider; **Pause** menghentikan animasi tanpa mereset posisi.
5. Tombol panel menyembunyikan seluruh UI untuk tampilan bersih.

## Stack

- [three.js](https://threejs.org/) via CDN
- `threex.planets` untuk tekstur
- HTML + CSS + JavaScript, satu file `index.html`, tanpa build step

Butuh koneksi internet pada pemuatan pertama karena tekstur dan library diambil dari CDN.

## Lisensi

MIT.
