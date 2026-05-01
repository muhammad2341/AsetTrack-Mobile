# AsseTrack Mobile Ap

Aplikasi mobile untuk manajemen aset perusahaan menggunakan Flutter.

## 🚀 Setup Project

### 1. Install dan Konfigurasi FVM

```bash
dart pub global activate fvm
git clone project
cd project (MASUK FOLDER PROJECT KALIAN)
dart pub global activate fvm
fvm install
fvm use
fvm flutter pub get
```

### pubget (update depeendency pubspec yaml)

```bash
fvm flutter pub get
```

### run

```bash
fvm flutter run
```

# 📦 BLoC & Repository Architecture

Dokumen ini menjelaskan konsep penggunaan **BLoC** dan **Repository** pada aplikasi Flutter.

---

## 🧠 Apa itu BLoC?

**BLoC (Business Logic Component)** adalah pola arsitektur untuk:

- Memisahkan **UI (tampilan)** dengan **logic aplikasi**
- Mengatur **state** aplikasi secara terstruktur

### 🔹 Fungsi BLoC

- Menerima input dari UI (**Event**)
- Memproses logic (validasi, API call)
- Menghasilkan output ke UI (**State**)

---

## 🔁 Alur BLoC

```
UI → Event → BLoC → State → UI
```

Contoh:

- User klik tombol login → kirim `LoginSubmitted`
- BLoC proses → emit `Loading`
- Setelah API → emit `Success` / `Failure`
- UI update sesuai state

---

## 🧩 Komponen BLoC

### 1. Event (Input dari UI)

Contoh:

```
LoginSubmitted(email, password)
```

### 2. State (Output ke UI)

Contoh:

```
AuthLoading
AuthSuccess
AuthFailure
```

### 3. BLoC (Logic Handler)

- Menghubungkan event → state
- Tempat logic utama berjalan

---

## 🗄️ Apa itu Repository?

**Repository** adalah layer yang bertugas untuk:

- Mengambil data dari sumber (API, database, local storage)
- Menyediakan data ke BLoC

---

## 🔹 Fungsi Repository

- Handle request API
- Parsing response
- Abstraksi sumber data

Contoh:

```
AuthRepository.login(email, password)
```

---

## 🔁 Alur Lengkap

```
UI → BLoC → Repository → API
        ←        ←
      State     Data
```

---

## ⚖️ Perbedaan BLoC vs Repository

| BLoC                      | Repository         |
| ------------------------- | ------------------ |
| Mengatur alur & state     | Mengambil data     |
| Berinteraksi dengan UI    | Tidak tahu UI      |
| Menggunakan event & state | Hanya fungsi       |
| Tempat business logic     | Tempat data access |

---

## ❓ Kenapa harus dipisah?

### ✅ Keuntungan:

#### 1. Clean Code

- UI tidak bercampur dengan logic & API

#### 2. Mudah Maintenance

- Perubahan API tidak mengubah UI

#### 3. Reusable

- Repository bisa dipakai banyak BLoC

#### 4. Testable

- BLoC & Repository bisa di-test terpisah

#### 5. Scalable

- Cocok untuk aplikasi besar / production

---

## ❌ Jika tidak dipisah

- Code sulit dibaca
- Sulit debug
- Tidak scalable
- UI jadi berantakan

---

## 🧠 Analogi Sederhana

- UI = kasir
- BLoC = manager
- Repository = pelayan
- API = dapur

Kasir tidak langsung ke dapur, tapi lewat manager dan pelayan.

---

## 📁 Struktur Folder yang Disarankan

```
lib/
 ├── pages/
 ├── bloc/
 ├── repository/
 └── main.dart
```

---

## 🔜 Next Step

- Implementasi BLoC untuk login
- Integrasi API ke repository
- State management lebih kompleks
- Token authentication

---
