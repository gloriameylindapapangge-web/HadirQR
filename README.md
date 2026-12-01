# Presensi — Absensi Siswa Berbasis QR Code

Aplikasi Flutter untuk presensi siswa dengan **QR Code dinamis** yang berganti setiap **5 detik**.
Guru menampilkan QR di HP/tablet/proyektor, lalu siswa memindainya dengan HP masing-masing.
Semua data **termasuk akun pengguna** disimpan di **Firebase Firestore** (tanpa Firebase Authentication).
Login dicocokkan dengan data akun di Firestore; password disimpan sebagai hash SHA-256 + salt.

## Peran & Fitur

| Peran | Fitur |
|-------|-------|
| **Admin** | Setup awal sekolah, dashboard ringkasan, kelola akun guru & siswa (tambah, ubah, nonaktifkan, hapus, atur ulang password), kelola kelas (dengan wali kelas) & mata pelajaran, rekap kehadiran per kelas per bulan |
| **Guru** | Mulai sesi presensi (kelas + mapel + materi), layar QR dinamis 5 detik dengan hitung mundur & daftar siswa yang hadir secara real-time, akhiri sesi (siswa yang belum absen otomatis **Alpa**), ubah status manual (Hadir/Izin/Sakit/Alpa), riwayat sesi |
| **Siswa** | Scan QR presensi, ringkasan & persentase kehadiran bulan ini, riwayat kehadiran dengan filter status |
| Semua | Login dengan email atau NIS/NIP, profil, ubah password, keluar (lupa password → hubungi admin) |

## Keamanan QR (anti titip absen)

1. Saat sesi berjalan, HP guru membuat **token acak baru tiap 5 detik** dan menyimpannya di
   `session_tokens/{sessionId}` (siswa **tidak bisa membaca** koleksi ini).
2. QR berisi `PRESENSI:<sessionId>:<token>`.
3. Saat siswa memindai, aplikasi menulis dokumen kehadiran beserta token tersebut. **Firestore Security
   Rules** memvalidasi di server bahwa token sama dengan token aktif (atau satu token sebelumnya sebagai
   toleransi jaringan), token diperbarui < 15 detik lalu (jam server), dan sesi masih aktif.
   Aplikasi juga memastikan siswa terdaftar di kelas sesi tersebut.
4. Foto/screenshot QR yang dikirim ke teman akan kedaluwarsa dalam hitungan detik.
5. ID dokumen kehadiran `sessionId_uidSiswa` sehingga satu siswa hanya tercatat sekali per sesi.

## Setup

### 1. Konfigurasi Firebase

```bash
npm install -g firebase-tools
dart pub global activate flutterfire_cli
firebase login
flutterfire configure --project=presensi-8f6aa
```

Di [Firebase Console](https://console.firebase.google.com/project/presensi-8f6aa) buat **Firestore Database**
(mode production). Firebase Authentication **tidak** diperlukan.

### 2. Deploy Security Rules

```bash
firebase deploy --only firestore:rules
```

### 3. Jalankan / build

```bash
flutter pub get
flutter run
flutter build apk --release
```

> Di Windows, jika build gagal dengan `Unable to establish loopback connection`, set variabel
> `TEMP`/`TMP` ke folder dengan path pendek (mis. `D:\tmp`) lalu ulangi build.

### 4. Pertama kali dipakai

Buka aplikasi → ketuk **"Pertama kali menggunakan?"** di halaman login → buat akun admin & nama sekolah.
Setelah itu admin menambahkan kelas, mata pelajaran, guru, dan siswa.

## Struktur Data Firestore

| Koleksi | Isi |
|---------|-----|
| `app/meta` | `initialized`, `schoolName` |
| `users/{uid}` | `name`, `email`, `role` (admin/guru/siswa), `idNumber` (NIS/NIP), `classId`, `className`, `active`, `passwordHash`, `salt` |
| `classes/{id}` | `name`, `homeroomId`, `homeroomName` |
| `subjects/{id}` | `name`, `code` |
| `sessions/{id}` | `teacherId`, `classId`, `subjectId`, `topic`, `status` (active/closed), `startedAt`, `endedAt`, `totalStudents` |
| `session_tokens/{sessionId}` | `token`, `prevToken`, `teacherId`, `updatedAt` |
| `attendances/{sessionId_uid}` | `sessionId`, `studentId`, `classId`, `subjectName`, `status` (hadir/izin/sakit/alpa), `method` (qr/manual), `createdAt` |

## Struktur Kode

```
lib/
├── core/           # tema, warna, format tanggal, validator
├── models/         # AppUser, SchoolClass, Subject, AttendanceSession, Attendance
├── services/       # AuthService, DataService, AttendanceService
├── widgets/        # komponen UI bersama
└── screens/
    ├── auth/       # login, setup admin pertama
    ├── admin/      # dashboard, pengguna, data master, rekap
    ├── guru/       # beranda, mulai sesi, layar QR, detail sesi, riwayat
    ├── siswa/      # beranda, scan QR, hasil scan, riwayat
    └── common/     # profil
```

## Catatan

- Akun dibuat oleh admin langsung dari aplikasi; cukup paket Spark (gratis), tanpa Cloud Functions.
- Email dan NIS/NIP harus unik karena dipakai untuk login.
- **Keterbatasan tanpa Firebase Authentication:** server tidak bisa mengenali siapa yang mengakses,
  sehingga aturan Firestore tidak membatasi baca/tulis berdasarkan peran (pembatasan peran dilakukan
  di aplikasi). Siapa pun yang memiliki konfigurasi Firebase aplikasi secara teknis dapat membaca/mengubah
  data lewat API. Validasi token QR tetap dijalankan di server.
