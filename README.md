# PPB Assignment 3

### Widget yang Digunakan:

#### 1. runApp()

`runApp()` digunakan untuk menjalankan aplikasi Flutter dan menentukan widget utama sebagai root aplikasi.

```dart
runApp(const MyApp());
```

---

#### 2. StatelessWidget

`StatelessWidget` adalah widget yang **tidak memiliki state** sehingga tampilannya tidak berubah selama aplikasi berjalan.

Contoh pada program:

```dart
class MyApp extends StatelessWidget
class RowColumnPage extends StatelessWidget
```

Widget ini hanya menampilkan UI tanpa perubahan data.

---

#### 3. MaterialApp

`MaterialApp` adalah widget utama yang menyediakan struktur dasar aplikasi berbasis **Material Design**.

Fungsinya antara lain:

* Mengatur **judul aplikasi**
* Mengatur **tema aplikasi**
* Menentukan **halaman utama**

```dart
MaterialApp(
  title: 'Flutter Demo',
  home: const RowColumnPage(),
)
```

---

#### 4. ThemeData

`ThemeData` digunakan untuk mengatur tema aplikasi seperti warna utama.

```dart
theme: ThemeData(
  colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
)
```

---

#### 5. Scaffold

`Scaffold` menyediakan struktur layout dasar aplikasi seperti **AppBar dan Body**.

```dart
Scaffold(
  appBar: AppBar(...),
  body: Column(...)
)
```

---

#### 6. AppBar

`AppBar` adalah bar yang muncul di bagian atas aplikasi yang biasanya berisi judul halaman.

```dart
AppBar(
  title: Text('My First App'),
  centerTitle: true
)
```

---

#### 7. Column

`Column` adalah widget layout yang menyusun widget **secara vertikal dari atas ke bawah**.

```dart
Column(
  children: [...]
)
```

Pada aplikasi ini, Column digunakan untuk menampilkan beberapa container secara berurutan.

---

#### 8. Row

`Row` adalah widget layout yang menyusun widget **secara horizontal dari kiri ke kanan**.

```dart
Row(
  children: [...]
)
```

Pada aplikasi ini Row digunakan untuk menampilkan ikon kategori.

---

#### 9. Container

`Container` adalah widget serbaguna yang digunakan untuk:

* Mengatur ukuran
* Memberi warna
* Mengatur margin
* Mengatur padding

```dart
Container(
  padding: EdgeInsets.all(20),
  color: Colors.pink[200],
)
```

---

#### 10. AspectRatio

`AspectRatio` digunakan untuk menjaga rasio lebar dan tinggi widget.

```dart
AspectRatio(
  aspectRatio: 1.0
)
```

Pada aplikasi ini digunakan agar gambar berbentuk **persegi**.

---

#### 11. Center

`Center` digunakan untuk menempatkan widget tepat di tengah.

```dart
Center(
  child: Image.network(...)
)
```

---

#### 12. Image.network

`Image.network` digunakan untuk menampilkan gambar dari internet menggunakan URL.

```dart
Image.network(
  'https://picsum.photos/200'
)
```

---

#### 13. Text

`Text` digunakan untuk menampilkan tulisan pada layar.

```dart
Text(
  "What image is that"
)
```

---

#### 14. Icon

`Icon` digunakan untuk menampilkan ikon dari **Material Icons**.

```dart
Icon(Icons.food_bank)
```

---

#### 15. IconButton

`IconButton` adalah tombol yang berisi ikon dan dapat ditekan untuk menjalankan suatu fungsi.

```dart
IconButton(
  onPressed: _incrementCounter,
  icon: Icon(Icons.add),
)
```

---

#### 16. StatefulWidget

`StatefulWidget` adalah widget yang memiliki **state yang dapat berubah selama aplikasi berjalan**.

Contoh pada program:

```dart
class CounterCard extends StatefulWidget
```

Widget ini digunakan untuk membuat **counter**.

---

#### 17. setState()

`setState()` digunakan untuk memperbarui state dan memerintahkan Flutter untuk membangun ulang tampilan.

```dart
setState(() {
  _counter++;
});
```

Setiap kali tombol ditekan, nilai counter akan bertambah dan UI diperbarui.