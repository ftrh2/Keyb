# for ngan

Game 3D orang-pertama sederhana: berjalan di atas meja kamar low-poly
pada malam hari dan menekan keyboard kartun yang 43 tombolnya dihuni
29 anjing laut dan 16 kucing. Tombol anjing laut berbunyi "ah!",
tombol kucing berbunyi "meow!", dan hewan di atas tombol ikut
tenggelam serta gepeng sesaat saat ditekan.

Di atas meja juga ada monitor menyala di belakang keyboard, lampu meja
menyala di samping monitor dekat anjing laut putih besar, tiga
tumpukan buku, gelas oranye, dan pensil.
Cahaya bulan masuk dari jendela.

**Di HP bisa dimainkan portrait maupun landscape.** Tidak ada
peringatan putar HP di awal dan tidak ada kunci orientasi: kamera,
FOV, dan kontrol menyesuaikan sendiri saat HP diputar, keyboard
tetap terlihat di layar tegak, dan backsound tetap jalan di kedua
orientasi.

## Cara main

Buka `index.html` di browser, dengan file `assets-data-1.js` sampai
`assets-data-8.js` tetap berada di folder yang sama — file-file itu
berisi model 3D, tekstur, dan suara game, dan dimuat otomatis oleh
`index.html`. Tidak perlu server. Di GitHub, aktifkan GitHub Pages
dari branch utama supaya game bisa dimainkan langsung dari browser.

- **Seret mouse / layar** — menoleh, mengikuti gerakan secara langsung
- **Cubit dua jari / roda mouse** — zoom kamera mendekat/menjauh
  (0,8x–2,8x, halus; mencubit tidak ikut menekan tombol atau
  memutar pandangan)
- **Ketuk anjing laut / kucing** — menekan tombol di bawahnya
- **Joystick kiri bawah (WALK)** — berjalan
- **Tombol putar & RESET kanan bawah** — memutar pandangan / kembali ke awal
  (RESET juga mengembalikan zoom ke bawaan)
- **Keyboard fisik** — tombol yang sama ikut tertekan (WASD / panah untuk berjalan)
- **Tombol ♪ Music on/off kanan atas** — menyalakan/mematikan backsound
  menenangkan (musik kotak musik lembut, mulai setelah sentuhan pertama)

## Isi repository

- `index.html` — halaman game beserta library three.js
- `assets-data-1.js` … `assets-data-8.js` — data aset game (model 3D,
  tekstur, suara) sebagai data URI base64, dipecah menjadi 8 file
  masing-masing di bawah 2 MB supaya bisa di-push ke GitHub; urutan
  muatnya diatur oleh `index.html`, jangan diganti namanya
- `README.md` — file ini

## Kredit model

- Kamar tidur low-poly: "Low poly isometric bedroom" oleh christian
  (Sketchfab), lisensi CC BY 4.0
- Pintu: "Door" oleh Arnau Rocher Alcayde (Sketchfab), lisensi CC BY 4.0
