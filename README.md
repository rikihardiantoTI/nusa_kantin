<div align="center">

# NusaKantin

**Aplikasi pemesanan menu kantin kampus yang responsif untuk Android, tablet, dan desktop.**

<img src="https://skillicons.dev/icons?i=flutter,dart" alt="Tech stack" />

</div>

## Fitur

- Pencarian dan filter kategori menu
- Detail menu dan pemilihan jumlah pesanan
- Keranjang pesanan dengan ringkasan harga
- Navigasi adaptif: `NavigationBar` di HP, `NavigationRail` di tablet/desktop
- Layout responsif — daftar menu (`ListView`) di layar kecil, grid
  (`GridView`) + panel detail di layar lebar
- Dukungan orientasi landscape serta teks berukuran besar

## Teknologi

- Flutter & Dart (Material Design)
- Arsitektur berlapis: `lib/data` dan `lib/domain`

## Menjalankan

```bash
git clone https://github.com/rikihardiantoTI/nusa_kantin.git
cd nusa_kantin
flutter pub get
flutter run
```

## Pengujian

Widget test responsivitas menggunakan `tester.view.physicalSize`:

- **HP** `Size(390, 844)` — menampilkan `NavigationBar` dan `ListView`
- **Tablet/desktop** `Size(900, 700)` — menampilkan `NavigationRail`,
  `GridView`, dan panel detail

```bash
flutter test test/widget/responsive_layout_test.dart
```

Hasil: **4 dari 4 widget test lulus**.

## Struktur proyek

```text
nusa_kantin/
├── lib/
│   ├── main.dart   # Entry point aplikasi
│   ├── data/       # Sumber data menu
│   └── domain/     # Model dan logika domain
├── test/           # Widget test responsivitas
├── Screenshot/     # Tangkapan layar aplikasi
└── android/        # Konfigurasi Android
```
