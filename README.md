# TerraCast Nusantara

**Sistem Informasi Cuaca Global, Aktivitas Seismik, dan Peringatan Dini Bencana Berbasis Flutter**

Proyek Ujian Akhir Semester (UAS) Mata Kuliah **Pemrograman Mobile** — Program Studi Teknik Informatika, Fakultas Sains dan Teknologi, Universitas Islam Negeri Maulana Malik Ibrahim Malang (2026).

- **Nama:** Ahmad Damar Amrullah
- **NIM:** 240605110220
- **Dosen Pengampu:** A'LA SYAUQI, M.Kom

---

## Deskripsi Singkat Aplikasi

**TerraCast Nusantara** adalah aplikasi mobile Flutter hasil pengembangan berkelanjutan dari proyek UTS **TerraCast**. Aplikasi ini mempertahankan seluruh fungsi inti UTS (pemantauan gempa bumi *real-time* BMKG TEWS, kalkulasi jarak episentrum Haversine, peta guncangan *Shakemap*, panduan keselamatan, dan cuaca berbasis GPS) lalu memperluasnya menggunakan **Clean Architecture (5 lapis)** dan **GetX** menjadi platform pemantauan cuaca global (termasuk Indeks UV berstandar WHO), gempa bumi Indonesia & global (USGS), peta interaktif OpenStreetMap dengan sinkronisasi GPS *live*, pusat peringatan dini Nowcast CAP BMKG & notifikasi bencana (cuaca ekstrem, gempa bumi, dan potensi tsunami), jaringan stasiun pemantau *live*, serta autentikasi lokal & profil pengguna.

---

## Fitur Utama Aplikasi

1. **Pemantauan Gempa Bumi Indonesia & Global:** Daftar gempa BMKG `M 5.0+`, `Gempa Dirasakan` (skala MMI), dan `Global (USGS M ≥ 4.5)`, dilengkapi pencarian wilayah dan kalkulasi jarak geodesik Haversine dari lokasi aktif pengguna.
2. **Rincian Parameter Gempa & Mitigasi:** Tampilan kedalaman, koordinat, status potensi tsunami, *toggle* **Peta Episentrum OpenStreetMap** (beserta garis jarak dari lokasi pengguna) & **BMKG Shakemap**, serta 4 langkah pedoman keselamatan.
3. **Prakiraan Cuaca Global & Indeks UV WHO:** Suhu terkini, *toggle* satuan `°C / °F`, latar langit atmosferik dinamis, prakiraan 24 jam dengan kurva *cubic-bezier*, ringkasan 5 hari, *Bento Grid* (Angin + kompas, Kelembapan & titik embun, Tutupan Awan, Jarak Pandang), serta kartu **Indeks UV** (skala 5 tingkat WHO, nilai puncak harian, spektrum warna, dan saran proteksi).
4. **Manajemen Lokasi Global & Wilayah Indonesia 4 Tingkat:** Deteksi GPS multi-tier, pencarian kota seluruh dunia (Open-Meteo Geocoding), daftar lokasi favorit, dan pemilih wilayah administratif Indonesia 4 tingkat (`wilayah.id`).
5. **Peta Interaktif Global & GPS Sync Live:** Peta OpenStreetMap dengan 5 filter layer (*Lokasi*, *BMKG*, *USGS Global*, *Stasiun*, *Polygon CAP*), ketuk koordinat untuk cek cuaca, tombol *recenter*, dan tombol **GPS Sync** *live*.
6. **Pusat Peringatan & Notifikasi Potensi Bencana:** Feed Nowcast CAP BMKG lengkap dengan poligon area terdampak, evaluasi otomatis bahaya cuaca, gempa bumi, & potensi tsunami, *channel* notifikasi OS terpisah (termasuk channel khusus Tsunami), filter ambang batas, serta tombol uji notifikasi (*Cuaca*, *Gempa*, *Tsunami*).
7. **Jaringan Stasiun Pemantau Live & Kontak Darurat:** Telemetri suhu, kelembapan, elevasi, dan pengukuran latensi API aktual (ms) pada 8 stasiun (5 BMKG + 3 WMO Global) beserta nomor darurat (`BNPB 117`, `BMKG 196`, `BASARNAS 115`).
8. **Autentikasi Lokal & Profil Pengguna:** Login, Register (*salted* SHA-256 pure Dart), Mode Tamu, halaman Profil Pengguna (statistik pantauan, edit Nama/Domisili/Bio, ringkasan kesiapsiagaan), dan Logout.

---

## Fitur dan Halaman Baru yang Ditambahkan pada UAS

| Halaman / Modul | Lokasi Berkas | Penjelasan & Integrasi Navigasi |
| :--- | :--- | :--- |
| **AuthScreen (Login, Register, Mode Tamu)** | `lib/uas/presentation/screens/auth_screen.dart` | Gerbang masuk awal (`_TerraCastRootGate`) bergaya *frosted glass* yang beralih mulus ke `MainUasShell` setelah login/daftar atau memilih Mode Tamu. |
| **Pembaruan WeatherHomeScreen & Indeks UV** | `lib/uas/presentation/screens/weather_home_screen.dart` & `weather_bento_grid.dart` | Tab 1 utama yang diperluas dengan prakiraan global Open-Meteo, Indeks UV WHO, *banner* Nowcast & gempa, serta pintasan header ke Lokasi, Peringatan, dan Profil. |
| **LocationManagerScreen** | `lib/uas/presentation/screens/location_manager_screen.dart` | Diakses lewat `Navigator.push` dari header lokasi Beranda; menyatukan GPS multi-tier, favorit, geocoding kota dunia, dan dropdown 4 tingkat `wilayah.id`. |
| **InteractiveMapScreen (Tab 3 Peta)** | `lib/uas/presentation/screens/interactive_map_screen.dart` | Tab baru berbasis OpenStreetMap dengan 5 *chip* filter layer, *tap-to-forecast*, *bottom sheet* inspeksi marker, dan tombol **GPS Sync** terkini. |
| **AlertCenterScreen (Tab 4 Peringatan)** | `lib/uas/presentation/screens/alert_center_screen.dart` | Tab baru berisi 2 sub-tab (*Nowcast BMKG CAP* + poligon peta & *Evaluasi & Notifikasi*) lengkap dengan tombol Uji Notifikasi Sistem, Uji Gempa, dan Uji Tsunami. |
| **StationsScreen (Tab 5 Stasiun)** | `lib/uas/presentation/screens/stations_screen.dart` | Tab baru untuk memantau kondisi dan latensi API (ms) 8 stasiun BMKG & WMO; mengetuk kartu stasiun langsung memindahkan pemantauan cuaca ke wilayah stasiun tersebut. |
| **ProfileScreen** | `lib/uas/presentation/screens/profile_screen.dart` | Diakses lewat `Navigator.push` dari avatar inisial di header Tab Cuaca atau Tab Stasiun; memuat statistik, form sunting profil, pintasan ke Tab Peringatan, dan tombol Logout. |
| **Perluasan SeismicScreen & DetailGempaScreen** | `lib/uas/presentation/screens/seismic_screen.dart` & `detail_gempa_screen.dart` | Menambahkan sub-tab ke-3 **Global (USGS)**, pencarian wilayah, serta *toggle* **Peta Episentrum OpenStreetMap** di samping BMKG Shakemap. |

---

## Teknologi dan Package yang Digunakan

- **Framework & Bahasa:** Flutter SDK & Dart (`sdk: ^3.13.3`), Clean Architecture 5 lapis (`domain`, `usecases`, `adapters`, `infrastructure`, `presentation`).
- **Build Android:** Android Gradle Plugin (AGP) `9.1.1`, Gradle Wrapper `9.3.1`, `compileSdk 37`.
- **Package Utama (`pubspec.yaml`):**
  - `get` (`^4.6.6`) — *State management* reaktif (`Rx`/`Obx`) & injeksi dependensi (`UasBinding`).
  - `http` (`^1.2.0`) — Komunikasi HTTP asinkron terpusat di `BmkgHttpClient` dengan *timeout* & *TTL cache*.
  - `flutter_map` (`^8.1.1`) & `latlong2` (`^0.10.1`) — Peta interaktif OpenStreetMap, marker gempa/stasiun, garis jarak, dan poligon CAP.
  - `geolocator` (`^12.0.0`) & `geocoding` (`^3.0.0`) — Deteksi GPS multi-tier & *reverse geocoding*.
  - `flutter_local_notifications` (`^23.0.3`) — Notifikasi lokal Android pada *channel* terpisah (cuaca, nowcast, gempa, dan tsunami).
  - `shared_preferences` (`^2.3.3`) — Penyimpanan lokal persisten (akun/sesi *salted* SHA-256, lokasi favorit, preferensi notifikasi, *offline weather cache*).
  - `google_fonts` (`^6.2.1`) & `intl` (`^0.19.0`) — Tipografi *Plus Jakarta Sans* / *Inter* dan format tanggal lokal `id_ID`.
- **Layanan API Publik Aktif:** Open-Meteo Forecast & Geocoding API, BMKG TEWS API, USGS Earthquake GeoJSON API, BMKG Nowcast RSS & CAP XML, Wilayah.id API, dan OpenStreetMap Tile Server.

---

## Struktur Folder Proyek

```text
terracast_uas/
├── android/               # Konfigurasi build Android (AGP 9.1.1, compileSdk 37, izin GPS & notifikasi)
├── lib/
│   ├── main.dart          # Entry point utama (mendelegasikan ke lib/uas/main.dart)
│   └── uas/
│       ├── domain/        # Entitas, kontrak repositori/layanan, strategi cuaca, kalkulator meteorologi
│       ├── usecases/      # Logika bisnis (cuaca, GPS, lokasi favorit, evaluasi alert, stasiun)
│       ├── adapters/      # Controller GetX & DTO konversi payload API
│       ├── infrastructure/# Konfigurasi API, HTTP client + TTL cache, parser XML CAP, repositori & layanan OS
│       ├── presentation/  # Binding GetX, tema atmosferik, widget modular, dan seluruh screen
│       └── main.dart      # TerraCastUasApp, _TerraCastRootGate, & MainUasShell (5 Tab)
├── test/
│   └── uas_test.dart      # 15 kasus pengujian otomatis (12 Unit Test & 3 Widget Test)
├── pubspec.yaml           # Deklarasi dependensi proyek
└── README.md              # Dokumentasi proyek
```

---

## Langkah Menjalankan Aplikasi

### Prasyarat
- Flutter SDK (dengan Dart SDK `^3.13.3`)
- Android SDK Platform 37 (`platforms;android-37`) & perangkat/emulator Android dengan koneksi internet aktif

### Perintah Menjalankan
```bash
# 1. Clone repositori
git clone https://github.com/zeroide0/mobile-programing-uas.git
cd mobile-programing-uas

# 2. Unduh dependensi Flutter
flutter pub get

# 3. Jalankan aplikasi pada emulator atau perangkat Android
flutter run
```

### Menjalankan Analisis Statis & Pengujian Otomatis
```bash
flutter analyze
flutter test
```
