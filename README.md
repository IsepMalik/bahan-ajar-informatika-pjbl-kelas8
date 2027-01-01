# bahan-ajar-informatika-pjbl-kelas8

Portal bahan ajar digital interaktif **Informatika Kelas VIII** berbasis **Project-Based Learning (PjBL) 6 Sintaks** untuk siswa **SMP Negeri 3 Bandung** (`8-1` s.d. `8-9`), mengacu pada buku *Informatika untuk SMP/MTs Kelas VIII (Edisi Revisi 2024)*.

## Struktur Repositori

```text
bahan-ajar-informatika-pjbl-kelas8/
├── index.html          # Portal utama bertema jingga (orange)
├── modules.json        # Daftar modul & status rilis (otomatis dibaca portal)
├── .nojekyll           # Agar GitHub Pages menyajikan seluruh aset dengan lancar
├── assets/
│   └── logosmpn3.png   # Logo SMP Negeri 3 Bandung
├── html/               # Simpan file modul .html mandiri di sini
└── epub/               # Simpan file modul .epub (ePUB 3) di sini
```

## Cara Publikasi ke GitHub Pages

1. Buat repositori baru di GitHub dengan nama **`bahan-ajar-informatika-pjbl-kelas8`** (Public).
2. Ekstrak seluruh isi file ZIP ini lalu unggah ke root repositori (bisa via **Add file → Upload files** atau `git push`).
3. Buka **Settings → Pages**.
4. Pada bagian **Build and deployment → Branch**, pilih **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
5. Portal akan aktif di alamat:
   `https://<username-github>.github.io/bahan-ajar-informatika-pjbl-kelas8/`

## Cara Menambahkan Modul Baru

1. Ekstrak file `.html` modul ke folder `html/`.
2. Unggah file `.epub` modul ke folder `epub/`.
3. Perbarui `modules.json` dengan 10 field lengkap (`id`, `title`, `chapter`, `project`, `desc`, `status`, `color`, `features`, `htmlUrl`, `epubUrl`).
