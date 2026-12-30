<div align="center">

<img src="gambar_readme/sampul.jpg" alt="Sampul film Spider-Man: The Last Slice" width="100%">

# The Last Slice

**Satu potong piza. Satu kotak yang terbang. Satu kota untuk dikejar.**

Film pendek animasi 3D bergaya LEGO dan komik, dibuat di Blender oleh **Tim DINGO**.

![Blender 5.2](https://img.shields.io/badge/Blender-5.2-F5792A?style=for-the-badge&logo=blender&logoColor=white)
![EEVEE](https://img.shields.io/badge/Render-EEVEE-1F2A5A?style=for-the-badge)
![63 detik](https://img.shields.io/badge/Durasi-63_detik-E0203F?style=for-the-badge)
![24 fps](https://img.shields.io/badge/24_fps-1080p-FFC928?style=for-the-badge)

[Tonton](#tonton-filmnya) • [Cerita](#cerita) • [Di balik layar](#di-balik-layar) • [Buka filenya](#buka-filenya) • [Tim](#tim-dingo)

</div>

---

## Tonton filmnya

<!-- VIDEO: tempel tautan https://github.com/user-attachments/assets/... di baris kosong bawah ini, lalu hapus blok poster -->

<div align="center">
<a href="The-Last-Slice.mp4"><img src="gambar_readme/poster.jpg" alt="Tonton film The Last Slice, 1 menit 3 detik" width="100%"></a>

**[Tonton versi penuh, 1080p dengan suara](The-Last-Slice.mp4)**
</div>

### Cuplikan

<div align="center">
<img src="gambar_readme/cuplikan.gif" alt="Cuplikan film: Miles lapar, melompat, mengejar kotak piza, dan berayun" width="80%">
</div>

![Enam adegan dari film](gambar_readme/galeri.jpg)

## Cerita

Miles kelaparan, dan hanya tersisa satu potong piza. Baru satu gigitan, angin menerbangkan kotaknya keluar jendela. Dia melompat, menembakkan jaring, berayun di antara gedung, dan akhirnya berhasil menangkap kotak itu.

<details>
<summary><b>Akhir ceritanya (spoiler)</b></summary>
<br>

Kotaknya kosong. Potongan terakhir itu ada di tangannya sejak tadi.

</details>

## Angka di balik film

| 1.515 | 36 | 21.146 | 30 | 56 |
|:---:|:---:|:---:|:---:|:---:|
| frame | shot kamera | segitiga untuk kamar dan kota | tulang di tiga rig | node penyusun jaring |

---

## Di balik layar

### Dunia dari balok sederhana

Kamar Miles dan kotanya disusun dari kubus dan silinder, lalu diberi bevel, stud, dan material. Versi awal kamar memakai sekitar 157.000 segitiga. Setelah dibentuk ulang, kamar **dan** seluruh kota hanya memakai 21.146.

![Tahap modeling dari bentuk dasar sampai hasil akhir](gambar_readme/modeling.jpg)

### Miles, mainan yang punya perasaan

Badannya kaku seperti minifigure asli: satu bagian, satu tulang, tanpa siku dan lutut.

![Miles dari rangka sampai masuk ke film](gambar_readme/miles.jpg)

Karena Miles bertopeng, seluruh emosinya ada di mata. Matanya dibentuk dari 12 titik, digerakkan enam tulang di setiap sisi, dan punya 24 bentuk ekspresi.

![Rig wajah dengan 12 tulang](gambar_readme/rig-wajah.jpg)

### Jaring yang menyusun dirinya sendiri

Animator hanya menggerakkan satu kurva. Geometry Nodes memilinnya menjadi tali, lalu memasang bagian LEGO di sepanjang tali secara otomatis.

![Empat tahap jaring](gambar_readme/jaring.jpg)

```mermaid
flowchart LR
    A[Tangan Miles] --> C[Rig jaring]
    B[Titik sasaran] --> C
    C --> D[Satu kurva]
    D --> E[Tali pilin]
    E --> F[Bagian LEGO]
    F --> G[Jaring siap ditembakkan]
```

### Berayun, lepas, salto

Titik jaring menempel di crane, dan badan Miles mengikuti busur di bawahnya. Adegan tenang memakai pose yang berganti tiap dua frame seperti stop motion, sedangkan adegan aksi bergerak halus di setiap frame.

<div align="center">
<img src="gambar_readme/ayunan.gif" alt="Miles menembak jaring, berayun, salto, lalu mendarat" width="80%">
</div>

### Tampilan seperti komik cetak

Gayanya dibangun dalam dua lapis. Material memotong bayangan menjadi tegas dan memberi titik halftone. Compositor menambahkan garis tinta, pendar, dan geser warna.

![Lapisan gaya komik satu per satu](gambar_readme/gaya-komik.jpg)

<details>
<summary><b>Masalah yang kami pecahkan</b></summary>
<br>

| Masalah | Solusi |
|---|---|
| Kamar terlalu berat | Geometri dibentuk ulang, detail kecil dipindah ke tekstur |
| Shader rumit, 358 node | Diringkas menjadi 44 node yang dipakai bersama |
| Mata hanya gambar cetak | Diganti mata 3D dengan tulang dan shape key |
| Jaring harus disusun satu per satu | Disusun otomatis dengan Geometry Nodes |
| Ayunan terasa lambat | Dipercepat 1,25 sampai 1,65 kali, paling cepat di titik terendah |

</details>

---

## Buka filenya

1. Unduh [`The-Last-Slice.blend`](The-Last-Slice.blend), lalu buka dengan Blender 5.2 atau yang lebih baru.
2. Tekan `Numpad 0` untuk melihat dari kamera film, lalu `Spasi` untuk memutar.
3. Tekan `Z` dan pilih **Rendered** untuk melihat gaya komiknya, atau `F12` untuk merender satu frame.

Semua model, tekstur, kamera, dan animasi ada di satu file itu. Suaranya ada di [versi video](The-Last-Slice.mp4). Blender perlu waktu untuk menyiapkan shader saat pertama dibuka.

## Tim DINGO

| Nama | Peran |
|---|---|
| Sitti Aminah | Environment, material, cahaya |
| Muhammad Dayyan Ghazanfar Latief | Miles, rig, jaring, animasi |
| Fa'iz Akbar Hizbullah | Kamera, efek, suara, judul |

Final Project mata kuliah Pemodelan 3D, Institut Teknologi Sepuluh Nopember.

## Referensi dan catatan

- *Spider-Man: Into the Spider-Verse*, Sony Pictures Imageworks
- TiNKLe: [membuat jaring LEGO](https://youtu.be/Pd_KgjkaP9g) dan [animasi berayun](https://youtu.be/w16axobnTrw)
- CNR_Animates: [rig wajah LEGO Spider-Man](https://youtu.be/uGnPdU8vZ7Y)
- Aneesh Arts: [shader bergaya Spider-Verse](https://youtu.be/c2H8VdyiXLY)

Sebagian model, rig, animasi, shader, dan audio dikerjakan dengan bantuan AI, lalu diarahkan dan direvisi oleh tim.

<sub>Proyek kuliah nonkomersial. Spider-Man dan Miles Morales adalah milik Marvel. LEGO adalah merek dagang The LEGO Group. Proyek ini tidak berafiliasi dengan keduanya.</sub>
