<img src="https://imgur.com/RYvZF9m.jpg" width="250">
<hr>

## Learning
```dart
// Code

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text("Aplikasi Hello World"),
        ),
        body: Center(
            child: Container(
                color: Colors.lightBlue,
                width: 150,
                height: 50,
                child: Text(
                  "Brikut ni adalah percobaan dengan tulisan panjang!",
                  // maxLines: 2,
                  // overflow: TextOverflow.ellipsis,
                  // softWrap: false,
                  style: TextStyle(
                      color: Colors.white,
                      fontStyle: FontStyle.italic,
                      fontWeight: FontWeight.w700,
                      fontSize: 17),
                ))),
      ),
    );
  }
}
```

- `Container` digunakan untuk membungkus widget lain

- property `color` digunakan untuk memberi warna
- property `width` digunakan untuk mengatur lebar
- property `height` digunakan untuk mengatur tinggi

- `maxlines` digunakan untuk membatasi garis
- `overflow` digunakan untuk membantu pemotongan kalimat (cth: `elipsis` untuk memberikan titik, pada kalimat yg terpoting
- `softWrap` digunakan untuk membantu memberikan _enter_ jika kalimat mencapai batas dimensi yg ada

- `TextStyle` digunakan untuk memberikan style pada text
- `fontStyle` digunakan untuk memberikan style secara khusus
- `fontWeight` digunakan untuk memberikan tebal tipis 
- `fontSize` digunakan untuk mengatur ukuran 
