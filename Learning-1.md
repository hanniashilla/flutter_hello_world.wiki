
<img src="https://i.imgur.com/AeO3Vdf.jpg" 
  width="250"
  display= "block"
  margin-left= "auto"
  margin-right= "auto">

<hr>
## Learning

```dart
// The Code

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text("Aplikasi Hello World"),),
        body: Center(child: Text("Hello World!")),
      ),
    );
  }
}

```
### Explanation
- `void main()` is the main function
- We use `StatelessWidget`, it means this State will not change
- We use `MaterialApp` that had a content
- `home` is the first widget that will be shown
- We use `Scaffold`, it's kind like a media to put a whole widget in the screen
- We use `AppBar` to make a Top Bar
- We use `Text` to make text in Top Bar
- We use `body` to make an usable area bottom of appBar
- We use `Center` so the body will going center based in both vertical and horizontal
- We use `Text` again, we will use this widget all around our course :D
