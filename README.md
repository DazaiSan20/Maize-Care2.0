# 🌽 MaizeCare - Aplikasi Monitoring Tanaman Jagung

Aplikasi mobile untuk monitoring kesehatan tanaman jagung dengan deteksi penyakit menggunakan AI/ML.

## ✨ Fitur Utama

- 🔐 **Autentikasi** - Login, Register, Forgot Password
- 📊 **Dashboard** - Monitoring real-time kondisi tanaman
- 📸 **Deteksi Penyakit** - Upload foto daun untuk deteksi penyakit menggunakan ML
- 📈 **Grafik Kelembaban** - Visualisasi data kelembaban 7 hari
- 🔔 **Notifikasi** - Push notification untuk update kondisi tanaman
- 👤 **Profil** - Manajemen akun pengguna

## 📁 Struktur Folder

```
maizecare/
├── lib/
│   ├── main.dart
│   ├── core/
│   │   ├── constants/
│   │   │   ├── colors.dart
│   │   │   └── text_styles.dart
│   │   └── utils/
│   ├── data/
│   │   ├── models/
│   │   ├── repositories/
│   │   └── services/
│   ├── presentation/
│   │   ├── widgets/
│   │   │   ├── custom_textfield.dart
│   │   │   ├── custom_button.dart
│   │   │   ├── custom_bottom_navbar.dart
│   │   │   └── info_card.dart
│   │   └── screens/
│   │       ├── auth/
│   │       ├── dashboard/
│   │       ├── monitoring/
│   │       ├── notification/
│   │       └── profile/
│   └── providers/
├── assets/
│   ├── images/
│   └── icons/
└── test/
```

## 🚀 Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/your-username/maizecare.git
cd maizecare
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Setup Assets

Buat folder assets dan tambahkan logo:
```
assets/
├── images/
│   └── logo.png
└── icons/
```

### 4. Run Aplikasi

```bash
flutter run
```

## 📦 Dependencies

- **provider** - State management
- **http/dio** - HTTP requests
- **shared_preferences** - Local storage
- **image_picker** - Upload gambar
- **fl_chart** - Grafik dan chart
- **hive** - Local database

## 🎨 Design Pattern

Aplikasi ini menggunakan **Clean Architecture** dengan pembagian:

- **Presentation Layer** - UI dan Widget
- **Domain Layer** - Business Logic
- **Data Layer** - API dan Local Storage

## 🔧 Konfigurasi

### API Configuration

Edit file `lib/data/services/api_service.dart`:

```dart
static const String baseUrl = 'https://your-api-url.com/api';
```

### Firebase (Optional)

Jika menggunakan Firebase untuk notifikasi:

1. Download `google-services.json` (Android)
2. Download `GoogleService-Info.plist` (iOS)
3. Tambahkan ke project sesuai dokumentasi Firebase

## 📱 Screenshots

| Splash | Login | Dashboard |
|--------|-------|-----------|
| ![Splash](screenshots/splash.png) | ![Login](screenshots/login.png) | ![Dashboard](screenshots/dashboard.png) |

| Monitoring | Notifikasi | Profil |
|------------|------------|--------|
| ![Monitoring](screenshots/monitoring.png) | ![Notifikasi](screenshots/notifikasi.png) | ![Profil](screenshots/profil.png) |

## 🧪 Testing

Jalankan unit test:

```bash
flutter test
```

## 📝 TODO

- [ ] Integrasi ML Model untuk deteksi penyakit
- [ ] Firebase Push Notification
- [ ] Export data ke PDF/Excel
- [ ] Mode offline
- [ ] Multi-language support
- [ ] Dark mode

## 👥 Tim Pengembang

- **Frontend Developer** - [Your Name]
- **Backend Developer** - [Backend Dev Name]
- **ML Engineer** - [ML Engineer Name]

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

## 📞 Kontak

Untuk pertanyaan atau saran:
- Email: support@maizecare.com
- Website: https://maizecare.com

---

⭐ Jangan lupa beri star jika project ini membantu!