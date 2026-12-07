# 📚 Catatan Kuliah

Aplikasi Android sederhana untuk mencatat materi kuliah, menyimpan catatan secara lokal, dan mengelola pengaturan pengguna. Dibuat menggunakan Kotlin dan Jetpack Compose sebagai project praktikum Pemrograman Mobile.

## ✨ Fitur Aplikasi

- **Tambah Catatan:** Menyimpan judul dan isi catatan kuliah.
- **Edit Catatan:** Mengubah catatan yang sudah tersimpan.
- **Hapus Catatan:** Menghapus catatan berdasarkan ID.
- **Penyimpanan Lokal:** Data catatan tersimpan menggunakan Room Database.
- **Pengaturan Nama:** Menyimpan nama mahasiswa menggunakan DataStore.
- **Tampilkan/Sembunyikan Isi:** Mengatur visibilitas isi catatan.
- **Persistensi Data:** Data tetap tersimpan meskipun aplikasi ditutup.

## 🛠️ Teknologi yang Digunakan

- Kotlin
- Android Studio
- Jetpack Compose
- Material Design 3
- Room Database
- DataStore Preferences
- Kotlin Coroutines & Flow
- MVVM Architecture

## 📂 Struktur Project

```text
com.example.catatankuliah
│
├── data
│   ├── catatan.kt
│   ├── CatatanDao.kt
│   ├── CatatanDatabase.kt
│   ├── CatatanRepository.kt
│   └── PengaturanDataStore.kt
│
├── ui
│   ├── CatatanEvent.kt
│   ├── CatatanScreen.kt
│   ├── CatatanUiState.kt
│   └── CatatanViewModel.kt
│
├── theme
│   ├── Color.kt
│   ├── Theme.kt
│   └── Type.kt
│
└── MainActivity.kt
```

## 💾 Penyimpanan Data

Aplikasi menggunakan dua jenis penyimpanan lokal:

- **Room Database:** Menyimpan daftar catatan, judul, isi, ID, dan waktu pembuatan.
- **DataStore Preferences:** Menyimpan nama pengguna dan preferensi tampilan isi catatan.

## 🚀 Cara Menjalankan

1. Clone atau download repository project.
2. Buka project menggunakan Android Studio.
3. Tunggu proses Gradle Sync selesai.
4. Jalankan aplikasi melalui emulator Android atau perangkat fisik.
5. Mulai membuat dan mengelola catatan kuliah.

## 🎯 Tujuan Project

Project ini dibuat untuk mempelajari pengembangan aplikasi Android menggunakan Kotlin, Jetpack Compose, pengelolaan state, arsitektur MVVM, serta penyimpanan data lokal menggunakan Room dan DataStore.

---

**Project:** Catatan Kuliah  
**Platform:** Android  
**Bahasa:** Kotlin  
**UI Framework:** Jetpack Compose
