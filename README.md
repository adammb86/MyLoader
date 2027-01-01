# MyLoader

Demo CursorLoader di Android (Java): memuat dan menampilkan daftar kontak telepon.

## Yang bisa dicoba

- Izinkan akses kontak saat diminta. Kontak yang punya nomor telepon tampil dalam daftar.
- Ketuk satu kontak untuk membuka aplikasi telepon dengan nomor selulernya.

## Isi proyek

- `MainActivity.java`: memuat kontak dengan `CursorLoader`
- `ContactAdapter.java`: menampilkan nama dan foto kontak
- `PermissionManager.java`: memeriksa dan meminta izin

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 4.0.3 (API 15) ke atas

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MyLoader.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MyLoader
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Di emulator, tambahkan dulu beberapa kontak supaya daftarnya tidak kosong.
- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.2. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
