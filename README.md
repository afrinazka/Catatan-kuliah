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

## 💾 Peny
