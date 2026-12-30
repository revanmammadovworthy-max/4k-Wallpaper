name: wallpaper_app
description: Wallpaper App
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  http: ^1.2.0
  permission_handler: ^11.3.0
  gal: ^2.3.1
  path_provider: ^2.1.2

flutter:
  uses-material-design: true
import 'dart:io';
import 'dart:typed_data';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'package:permission_handler/permission_handler.dart';
import 'package:gal/gal.dart';
import 'package:path_provider/path_provider.dart';

void main() => runApp(const WallpaperApp());

class WallpaperApp extends StatelessWidget {
  const WallpaperApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Wallpaper App',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark().copyWith(
        scaffoldBackgroundColor: const Color(0xFF0F0F13),
        primaryColor: const Color(0xFFFF9800),
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});
  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  final List<String> categories = ['random', 'nature', 'city', 'animals', 'abstract', 'space'];
  String selectedCat = 'random';
  final List<String> urls = [];
  bool loading = true;
  int seed = DateTime.now().millisecondsSinceEpoch % 100000;

  @override
  void initState() {
    super.initState();
    requestPermission();
    loadWallpapers();
  }

  Future<void> requestPermission() async {
    if (Platform.isAndroid) {
      final status = await Permission.photos.request();
      if (status.isDenied) await Permission.storage.request();
    } else if (Platform.isIOS) {
      await Permission.photosAddOnly.request();
    }
  }

  Future<void> loadWallpapers() async {
    setState(() { loading = true; urls.clear(); });
    for (int i = 0; i < 12; i++) {
      seed++;
      urls.add('https://picsum.photos/seed/${selectedCat}_$seed/400/700');
    }
    setState(() => loading = false);
  }

  Future<void> saveToGallery(String thumbUrl) async {
    try {
      final fullUrl = thumbUrl.replaceAll('/400/700', '/1080/1920');
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Saving...'), duration: Duration(seconds: 1)),
      );
      final response = await http.get(Uri.parse(fullUrl));
      if (response.statusCode != 200) throw Exception('Download failed');
      final Uint8List bytes = response.bodyBytes;
      final tempDir = await getTemporaryDirectory();
      final file = File('${tempDir.path}/wallpaper_${DateTime.now().millisecondsSinceEpoch}.jpg');
      await file.writeAsBytes(bytes);
      await Gal.putImage(file.path, album: 'Wallpapers');
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('✅ Saved to Gallery!'), backgroundColor: Colors.green),
        );
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('❌ Failed: $e'), backgroundColor: Colors.red),
        );
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: const Color(0xFF0F0F13),
        title: const Text.rich(TextSpan(children: [
          TextSpan(text: '🖼️ '),
          TextSpan(text: 'Wallpaper', style: TextStyle(color: Color(0xFFFF9800))),
          TextSpan(text: ' App'),
        ])),
        actions: [
          IconButton(
            icon: const Icon(Icons.refresh, color: Color(0xFFFF9800)),
            onPressed: loadWallpapers,
          ),
        ],
      ),
      body: Column(children: [
        SizedBox(
          height: 50,
          child: ListView.separated(
            scrollDirection: Axis.horizontal,
            padding: const EdgeInsets.symmetric(horizontal: 12),
            itemCount: categories.length,
            separatorBuilder: (_, __) => const SizedBox(width: 8),
            itemBuilder: (_, i) {
              final cat = categories[i];
              final active = cat == selectedCat;
              return ChoiceChip(
                label: Text(cat[0].toUpperCase() + cat.substring(1)),
                selected: active,
                selectedColor: const Color(0xFF3A2A1A),
                backgroundColor: const Color(0xFF1E1E24),
                labelStyle: TextStyle(
                  color: active ? const Color(0xFFFF9800) : Colors.grey[300],
                  fontWeight: active ? FontWeight.bold : FontWeight.normal,
                ),
                onSelected: (_) { setState(() => selectedCat = cat); loadWallpapers(); },
              );
            },
          ),
        ),
        Expanded(
          child: loading
            ? const Center(child: CircularProgressIndicator(color: Color(0xFFFF9800)))
            : GridView.builder(
                padding: const EdgeInsets.all(12),
                gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                  crossAxisCount: 2, crossAxisSpacing: 10, mainAxisSpacing: 10, childAspectRatio: 9 / 16,
                ),
                itemCount: urls.length,
                itemBuilder: (_, i) {
                  final url = urls[i];
                  return GestureDetector(
                    onTap: () => _openPreview(url),
                    child: ClipRRect(
                      borderRadius: BorderRadius.circular(14),
                      child: Stack(fit: StackFit.expand, children: [
                        Image.network(url, fit: BoxFit.cover,
                          loadingBuilder: (ctx, child, progress) => progress == null
                            ? child
                            : const Center(child: CircularProgressIndicator(strokeWidth: 2)),
                          errorBuilder: (_, __, ___) => const Center(child: Icon(Icons.broken_image)),
                        ),
                        Positioned(
                          bottom: 8, right: 8,
                          child: GestureDetector(
                            onTap: () => saveToGallery(url),
                            child: Container(
                              width: 38, height: 38,
                              decoration: BoxDecoration(
                                color: Colors.black.withOpacity(0.7), shape: BoxShape.circle,
                                border: Border.all(color: Colors.white24),
                              ),
                              child: const Icon(Icons.save_alt, color: Colors.white, size: 20),
                            ),
                          ),
                        ),
                      ]),
                    ),
                  );
                },
              ),
        ),
      ]),
    );
  }

  void _openPreview(String url) {
    showDialog(
      context: context,
      builder: (_) => Dialog(
        backgroundColor: Colors.black, insetPadding: const EdgeInsets.all(12),
        child: Column(mainAxisSize: MainAxisSize.min, children: [
          Flexible(child: Image.network(url.replaceAll('/400/700', '/1080/1920'), fit: BoxFit.contain)),
          Padding(
            padding: const EdgeInsets.all(12),
            child: Row(mainAxisAlignment: MainAxisAlignment.spaceEvenly, children: [
              ElevatedButton.icon(
                icon: const Icon(Icons.save_alt), label: const Text('Save to Gallery'),
                style: ElevatedButton.styleFrom(backgroundColor: Colors.blue, foregroundColor: Colors.white),
                onPressed: () { Navigator.pop(context); saveToGallery(url); },
              ),
              ElevatedButton.icon(
                icon: const Icon(Icons.close), label: const Text('Close'),
                style: ElevatedButton.styleFrom(backgroundColor: Colors.grey[800], foregroundColor: Colors.white),
                onPressed: () => Navigator.pop(context),
              ),
            ]),
          ),
        ]),
      ),
    );
  }
}
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.wallpaper_app">

    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="29"/>

    <application
        android:label="Wallpaper App"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:theme="@style/LaunchTheme"
            android:configChanges="orientation|keyboardHidden|keyboard|screenSize|smallestScreenSize|locale|layoutDirection|fontScale|screenLayout|density|uiMode"
            android:hardwareAccelerated="true"
            android:windowSoftInputMode="adjustResize">
            <meta-data
                android:name="io.flutter.embedding.android.NormalTheme"
                android:resource="@style/NormalTheme"/>
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
        <meta-data
            android:name="flutterEmbedding"
            android:value="2"/>
    </application>
</manifest>
name: Build APK
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'zulu'
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
          channel: 'stable'
      - run: flutter pub get
      - run: flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: app-release
          path: build/app/outputs/flutter-apk/app-release.apk
