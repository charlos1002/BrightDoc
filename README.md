# Peningkatan Kualitas Foto Dokumen Yang Buram atau Gelap

## Pengenalan

* **Kelompok:** BrightDoc
* **Kelas:** RB
* **Topik:** 08
* **Mata Kuliah:** Pengolahan Citra Digital (IF 25-40410)
* **Dosen Pengampu:** Mohamad Idris, S.Si., M.Sc.

### Anggota Kelompok

| No | NIM | Nama |
| :---: | :---: | :--- |
| 1 | 122140092 | Syuhada Rantisi |
| 2 | 123140007 | Taufiqur Rahman |
| 3 | 123140113 | Roberto Charlos Sagala |
| 4 | 123140016 | Ilyas Ramadhan |

---

## Struktur Repositori

```text
├── BrightDoc_Enhancement.ipynb          # Notebook utama implementasi dan evaluasi metode
├── README.md           # Dokumentasi dan panduan penggunaan repositori
└── referensi/          # Dataset citra dokumen referensi
```

---

## Instruksi Penggunaan

Ikuti langkah-langkah berikut untuk menjalankan proyek ini melalui Google Colab:

1. **Unduh Repositori:**
   * Klik tombol **`<> Code`** di bagian atas halaman repositori ini, lalu pilih **`Download ZIP`**.
2. **Ekstrak File:**
   * Ekstrak file `.zip` yang telah diunduh di komputer Anda hingga muncul folder proyek beserta isinya (file `.ipynb` dan folder `referensi/`).
3. **Unggah Notebook ke Google Colab:**
   * Buka [Google Colab](https://colab.research.google.com/).
   * Pilih menu **`File > Upload notebook`**, lalu unggah file `.ipynb` dari hasil ekstraksi tadi.
4. **Jalankan Sel Secara Berurutan:**
   * Jalankan seluruh sel (*cell*) dari atas ke bawah satu per satu.
   * **Penting (Sel 3):** Ketika menjalankan **Sel 3**, pilih dan unggah seluruh file gambar yang berada di dalam folder **`referensi/`** hasil ekstraksi sebelumnya.
5. **Selesai & Pengujian Mandiri:**
   * Lanjutkan menjalankan sel-sel berikutnya hingga seluruh proses evaluasi (PSNR, SSIM, dan akurasi OCR) selesai ditampilkan.
   * Pada sel pengujian terakhir, Anda juga dapat mengunggah foto dokumen pribadi dari perangkat Anda untuk menguji hasil peningkatan kualitas citra secara langsung.