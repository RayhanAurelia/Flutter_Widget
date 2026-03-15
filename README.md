# flutter_widget

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Widget yang saya temukan

### 1. Root Widget (`MyApp`)

Aplikasi dimulai dari fungsi:

`runApp(const MyApp());`

Artinya, `MyApp` menjadi root widget aplikasi.

Di dalam `MyApp` terdapat:

- `MaterialApp` sebagai root struktur UI (mengatur theme, navigator, dan routes)
- `home: RowColumnPage()` sebagai halaman pertama yang ditampilkan

### 2. Halaman Utama: `RowColumnPage` (`Scaffold`)

`RowColumnPage` menggunakan `Scaffold` sebagai kerangka utama halaman, yang terdiri dari:

1. `AppBar`
   - `Text('My First App')`
2. `Body` berupa `Column`

### 3. Isi `Body` (`Column`)

#### A. `Container` (Gambar)

Widget ini menampilkan gambar dari internet.

Struktur:

```text
Container
└─ AspectRatio(aspectRatio: 1.0)
	└─ Container
		└─ Center
			└─ Image.network
```

#### B. `Container` (Teks)

Menampilkan teks di bawah gambar.

Struktur:

```text
Container
└─ Text('What image is that')
```

#### C. `Container` (Kategori Ikon)

Menampilkan tiga kategori menggunakan kombinasi `Row` dan `Column`.

Struktur:

```text
Container
└─ Row
	├─ Column
	│  ├─ Icon(Icons.food_bank)
	│  └─ Text("Food")
	├─ Column
	│  ├─ Icon(Icons.landscape)
	│  └─ Text("Scenery")
	└─ Column
		├─ Icon(Icons.people)
		└─ Text("People")
```

#### D. `CounterCard` (`StatefulWidget`)

Bagian ini menunjukkan penggunaan `StatefulWidget` untuk membuat counter sederhana.

Struktur:

```text
Container
└─ Row
	├─ Text("Counter here: x")
	└─ Container
		└─ IconButton(Icons.add)
```

Nilai counter bertambah setiap kali tombol `+` ditekan.
