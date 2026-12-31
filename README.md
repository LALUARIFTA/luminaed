# LuminaEd

Dibuat oleh [Lalu Arif Trasna Ashari](https://github.com/LALUARIFTA) · [Portofolio](https://porto.laluarif.site/)

Dashboard *classroom intelligence* untuk guru: triage tugas harian, jadwal mengajar, beban kerja, dan ringkasan AI dalam satu layar.

**[Buka demo LuminaEd](https://laluarifta.github.io/luminaed/)** — pilih **Full Schedule** untuk melihat jadwal mengajar. Gunakan data contoh, bukan data siswa sungguhan.

[![Preview LuminaEd](docs/preview.webp)](https://laluarifta.github.io/luminaed/)

## Fitur

- **Today Command Feed** — daftar tugas dengan filter kategori, pencarian, pengurutan, pagination, dan aksi massal.
- **KPI & Workload** — kartu triage, donut chart beban kerja, dan ringkasan AI yang ikut berubah saat data diedit.
- **Teaching Schedule** — jadwal period 1–4 dengan status *ongoing* / *upcoming*.
- **CRUD penuh** — tambah, edit, selesaikan, dan hapus item lewat modal; data tersimpan di `localStorage`.
- **Tampilan pendukung** — Grading Queue, Inbox, Student Flags, Tool Stack, Class Roster, Schedule, Time Saved, dan Settings.
- **Responsif** — sidebar dapat dilipat di desktop dan menjadi drawer di mobile.

## Teknologi

- HTML5 + Tailwind CSS (Play CDN)
- JavaScript vanilla (ES6)
- Lucide Icons
- Google Fonts — Inter & Plus Jakarta Sans

Tidak perlu proses build. Tailwind CSS, ikon, font, dan foto dimuat dari layanan eksternal sehingga memerlukan koneksi internet.

> **Template frontend/demo:** data tugas hanya tersimpan di browser masing-masing melalui `localStorage`. Tidak ada backend, akun pengguna, integrasi EdTech, atau layanan AI yang terhubung. Jangan masukkan data siswa sungguhan.

## Struktur Proyek

```text
luminaed/
├── index.html
├── assets/
│   ├── css/
│   │   └── styles.css
│   └── js/
│       ├── tailwind-config.js
│       ├── data.js
│       └── app.js
├── docs/
│   └── preview.webp
├── .gitignore
└── README.md
```

| Path | Isi |
| --- | --- |
| `index.html` | Markup halaman, sidebar, topbar, modal, dan drawer. |
| `assets/css/styles.css` | Variabel tema, latar aurora, scrollbar, dan animasi. |
| `assets/js/tailwind-config.js` | Palet `brand` / `accent` / `obsidian` serta font dan shadow. |
| `assets/js/data.js` | Data contoh: command items, jadwal, roster, dan tool stack. |
| `assets/js/app.js` | State, render SPA, CRUD, filter, pagination, toast, dan localStorage. |

## Menjalankan

Buka `index.html` langsung di browser, atau jalankan server statis:

```bash
python -m http.server 8000
# atau
npx serve .
```

Lalu buka <http://localhost:8000>.

### Publikasi dengan GitHub Pages

Push repository ke GitHub, lalu buka **Settings → Pages → Build and deployment**. Pilih **Deploy from a branch**, branch `main`, dan folder `/ (root)`, kemudian simpan. Setelah deployment selesai, buka **Visit site** untuk melihat demo di repositori kamu.

## Kustomisasi

- **Data awal** — ubah `DEFAULT_ITEMS`, `TEACHING_SCHEDULE`, `CLASS_ROSTER_DATA`, dan `EDTECH_TOOLS` di `assets/js/data.js`.
- **Warna & tipografi** — ubah palet `brand`, `accent`, `obsidian` di `assets/js/tailwind-config.js`.
- **Gaya tambahan** — sunting `assets/css/styles.css`.
- **Identitas guru** — ganti `Nadia Wijaya`, `Lead Teacher`, dan sapaan `Good morning` di `index.html` serta `assets/js/app.js`.

Data demo disimpan di `localStorage` dengan key `luminaed_command_state_v1`. Gunakan **Settings → Reset Data Awal** untuk kembali ke kondisi awal.
