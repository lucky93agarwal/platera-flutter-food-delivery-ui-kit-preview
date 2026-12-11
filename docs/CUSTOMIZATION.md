# Customizing Platera – step-by-step guide

This guide shows how to turn the Platera Flutter food delivery UI kit into **your own app**: new name and package, your brand colours, another language, a different default theme, real API data, your own icon and splash, and a release build.

All paths below are relative to the project root of the Platera source code.

> Requirements: Flutter 3.38+ (Dart 3), Android Studio or VS Code, Xcode for iOS.

---

## 1. Run the project first

```bash
flutter pub get
flutter run
```

Get it running unchanged before you customize anything – it makes problems much easier to find.

---

## 2. Rename the app and the package

Platera uses these identifiers out of the box:

| What | Where | Default |
|---|---|---|
| App name inside the UI | `lib/constants/string.dart` → `AppStrings.appName` | `Platera` |
| Android launcher name | `android/app/src/main/AndroidManifest.xml` → `android:label` | `Platera` |
| iOS home-screen name | `ios/Runner/Info.plist` → `CFBundleDisplayName` | `Platera` |
| Android application ID | `android/app/build.gradle.kts` → `namespace` and `applicationId` | `com.platera.app` |
| iOS bundle ID | `ios/Runner.xcodeproj/project.pbxproj` → `PRODUCT_BUNDLE_IDENTIFIER` | `com.platera.app` |
| Dart package name | `pubspec.yaml` → `name:` | `platera` |

### 2.1 Display name

`lib/constants/string.dart`:

```dart
static String get appName => _t('appName', 'Platera'); // → 'Tiffin Box'
```

Every string that contains `{app}` (for example "Welcome to {app}!") picks up the new name automatically, in every language.

`android/app/src/main/AndroidManifest.xml`:

```xml
<application
    android:label="Tiffin Box"
    ...>
```

`ios/Runner/Info.plist`:

```xml
<key>CFBundleDisplayName</key>
<string>Tiffin Box</string>
```

### 2.2 Application ID / bundle ID

Android – `android/app/build.gradle.kts`:

```kotlin
android {
    namespace = "com.yourcompany.tiffinbox"
    defaultConfig {
        applicationId = "com.yourcompany.tiffinbox"
        ...
    }
}
```

Then move `android/app/src/main/kotlin/com/platera/app/MainActivity.kt` to `kotlin/com/yourcompany/tiffinbox/MainActivity.kt` and change its first line:

```kotlin
package com.yourcompany.tiffinbox
```

iOS – open `ios/Runner.xcworkspace` in Xcode → **Runner** target → **Signing & Capabilities** → set **Bundle Identifier** to `com.yourcompany.tiffinbox` and choose your team. (This updates `PRODUCT_BUNDLE_IDENTIFIER` for you.)

### 2.3 Dart package name (optional)

Only needed if you want `package:tiffin_box/...` imports. Change `name: platera` in `pubspec.yaml`, then replace every `package:platera/` with `package:tiffin_box/` across `lib/` and `test/` (your IDE's *Replace in Files* does this in one go), and run `flutter pub get`.

---

## 3. Change the colours

All colours live in **one file**: `lib/constants/color.dart`. It is an extension on `ThemeData`, and every colour has a light and a dark value:

```dart
extension AppTheme on ThemeData {
  bool get isDark => brightness == Brightness.dark;

  // Brand
  Color get appColor =>
      isDark ? const Color(0xFFF04A57) : const Color(0xFFE23744);
  Color get appColorDeep =>
      isDark ? const Color(0xFFB81D35) : const Color(0xFFB0172F);

  // Second brand colour (gold): badges, ratings, highlights
  Color get accentColor =>
      isDark ? const Color(0xFFFFC52E) : const Color(0xFFF4B400);

  // Main brand gradient (buttons, logo, selected states)
  List<Color> get brandGradient => const [Color(0xFFF2545F), Color(0xFFC81E3A)];
  ...
}
```

Widgets read colours like this, so nothing else needs to change:

```dart
final theme = Theme.of(context);
Container(color: theme.appColor);
```

**Example – switch to a green brand:**

```dart
Color get appColor =>
    isDark ? const Color(0xFF34C77B) : const Color(0xFF138A4B);
Color get appColorDeep =>
    isDark ? const Color(0xFF1E8F55) : const Color(0xFF0B6B38);
List<Color> get brandGradient => const [Color(0xFF2BB673), Color(0xFF0B6B38)];
List<Color> get walletGradient => const [Color(0xFF1FA463), Color(0xFF0A4D2A)];
```

Also update the Material seed colour in `lib/main.dart` so system widgets (switches, progress bars, text selection) match:

```dart
colorScheme: ColorScheme.fromSeed(
  seedColor: const Color(0xFF138A4B), // was 0xFFE23744
  brightness: brightness,
),
```

Tip: change one colour, hot-restart, check a few screens in **both** light and dark mode, then continue.

### Font

The app uses Poppins (`assets/fonts/`, registered in `pubspec.yaml`, set with `fontFamily: 'Poppins'` in `lib/main.dart`). Poppins includes Devanagari, so Hindi renders in the same family. If you switch fonts, choose one that covers every language you ship.

---

## 4. Add a language

Platera has a small built-in localization layer (no extra package):

- `lib/constants/string.dart` – `AppStrings`: every English text, as a getter.
- `lib/core/localization/hi.dart` – Hindi text, keyed by the getter name.
- `lib/core/localization/app_language.dart` – the list of languages and their translation maps.
- `lib/controllers/language_controller.dart` – saves the choice with GetStorage and reloads the app in the new language.

Any key a translation leaves out falls back to English, so you can translate gradually.

### Example: add Marathi (मराठी)

**Step 1 – create `lib/core/localization/mr.dart`** with the same keys as `hi.dart`:

```dart
// Marathi translations, keyed by AppStrings getter name.
// Keys left out fall back to English. `{app}` = app name.

const Map<String, String> mrStrings = {
  'next': 'पुढे',
  'getStarted': 'सुरू करा',
  'orderFoodTitle': 'जेवण ऑर्डर करा',
  'signInWithPhoneNumber': 'फोन नंबरने साइन इन करा',
  // ...copy the rest of the keys from hi.dart and translate them
};

// Translated lists (same length and order as the English list)
const Map<String, List<String>> mrLists = {};
```

**Step 2 – register it in `lib/core/localization/app_language.dart`:**

```dart
import 'package:platera/core/localization/mr.dart';

static const Map<String, Map<String, String>> translations = {
  'hi': hiStrings,
  'mr': mrStrings,
};
static const Map<String, Map<String, List<String>>> listTranslations = {
  'hi': hiLists,
  'mr': mrLists,
};
```

**Step 3 – turn it on in the same file** (Marathi is already listed, just not available yet):

```dart
AppLanguage(
  code: 'mr',
  name: 'Marathi',
  nativeName: 'मराठी',
  isAvailable: true,
),
```

That's it – Marathi now appears as selectable on **Profile → Language**. Choosing it saves `languageCode` in GetStorage and rebuilds every screen in the new language.

To **remove** Hindi, set `isAvailable: false` on the `hi` entry (and optionally delete `hi.dart` and its two map entries).

---

## 5. Dark mode defaults

The theme choice is handled by `lib/controllers/global_controller.dart`:

```dart
// null = follow the device setting
ThemeMode get themeMode {
  final bool? isDark = getStorage.read('isDark');
  if (isDark == null) return ThemeMode.system;
  return isDark ? ThemeMode.dark : ThemeMode.light;
}
```

By default the app **follows the phone's setting** until the user picks a theme in Profile. To change the first-launch default:

```dart
// Always start in dark mode until the user changes it
if (isDark == null) return ThemeMode.dark;

// ...or always start in light mode
if (isDark == null) return ThemeMode.light;
```

To change the theme from code (for example from your own settings screen):

```dart
Get.find<GlobalController>().setDarkMode(true); // saves + applies instantly
Get.find<GlobalController>().toggleTheme();
```

To ship **light only**, return `ThemeMode.light` always and hide the dark-mode row in the profile/settings screen.

---

## 6. Replace mock data with your API

Platera is a **UI kit**: every controller in `lib/controllers/` holds demo data, marked with the comment `// Demo data (static data for the UI kit)`. The screens only read from controllers, so you replace data in the controller and the UI stays the same.

Example: the Home feed (`lib/controllers/home_feed_controller.dart`) currently has:

```dart
class HomeFeedController extends GetxController {
  // Demo data (static data for the UI kit)
  final discounted = <FeedRestaurant>[ FeedRestaurant(...), ... ];
  final recommended = <FeedRestaurant>[ FeedRestaurant(...), ... ];
  ...
}
```

and the model `Restaurant` lives in `lib/controllers/category_controller.dart`:

```dart
class Restaurant {
  final String name;
  final String distance;
  final String rating;
  final String reviews;
  final String deliveryFee;
  final String image;
  final bool isPromo;
  final bool isFavorite;
  ...
}
```

### Step 1 – add the `http` package

```bash
flutter pub add http
```

### Step 2 – add a `fromJson` factory to `Restaurant`

```dart
factory Restaurant.fromJson(Map<String, dynamic> json) => Restaurant(
      name: json['name'] as String,
      distance: '${json['distance_km']} km',
      rating: '${json['rating']}',
      reviews: '${json['reviews_count']}',
      deliveryFee: '₹${json['delivery_fee']}',
      image: json['image_url'] as String,
      isPromo: json['is_promo'] as bool? ?? false,
      isFavorite: json['is_favorite'] as bool? ?? false,
    );
```

> Demo images in `lib/constants/images.dart` (`AppImages.*`) are already image URLs (Unsplash placeholders) shown with `Image.network(...)`, so an `image_url` from your API works without changing the card widgets.

### Step 3 – create an API service, e.g. `lib/core/api/restaurant_api.dart`

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import 'package:platera/controllers/category_controller.dart';

class RestaurantApi {
  static const String baseUrl = 'https://api.example.com';

  Future<List<Restaurant>> fetchRecommended() async {
    final res = await http.get(Uri.parse('$baseUrl/restaurants/recommended'));
    if (res.statusCode != 200) {
      throw Exception('Failed to load restaurants (${res.statusCode})');
    }
    final List data = jsonDecode(res.body) as List;
    return data
        .map((e) => Restaurant.fromJson(e as Map<String, dynamic>))
        .toList();
  }
}
```

### Step 4 – load it in the GetX controller

```dart
class HomeFeedController extends GetxController {
  final _api = RestaurantApi();

  final recommended = <FeedRestaurant>[].obs;
  final isLoading = false.obs;
  final error = RxnString();

  @override
  void onInit() {
    super.onInit();
    loadRecommended();
  }

  Future<void> loadRecommended() async {
    isLoading.value = true;
    error.value = null;
    try {
      final list = await _api.fetchRecommended();
      recommended.assignAll(
        list.map((r) => FeedRestaurant(restaurant: r)),
      );
    } catch (e) {
      error.value = e.toString();
    } finally {
      isLoading.value = false;
    }
  }
  ...
}
```

### Step 5 – show loading and errors

The recommended list in `lib/ui/widget/home_sections.dart` is already wrapped in `Obx`, so it rebuilds by itself once `recommended` is an `RxList`:

```dart
Obx(
  () => Column(
    children: [
      for (final FeedRestaurant feed in controller.visibleRecommended)
        Padding(
          padding: const EdgeInsets.only(bottom: 16),
          child: SoftCard(
            onTap: controller.openRestaurant,
            child: RestaurantInfoRow(restaurant: feed.restaurant, ...),
          ),
        ),
    ],
  ),
),
```

Add a loading and an error state at the top of that `Obx`:

```dart
Obx(() {
  if (controller.isLoading.value) {
    return const Center(child: CircularProgressIndicator());
  }
  if (controller.error.value != null) {
    return TextButton(
      onPressed: controller.loadRecommended,
      child: const Text('Retry'),
    );
  }
  return Column(children: [ /* existing cards as above */ ]);
}),
```

Repeat the same pattern for other controllers (orders, wallet, cart, profile…). Login/OTP (`login_controller.dart`, `otp_controller.dart`), payments and tracking (`driver_controller.dart`) are simulated – replace their timers/demo values with your backend calls the same way.

**Google Maps:** the map on *Set location* uses `google_maps_flutter`. Put your key in `android/app/src/main/AndroidManifest.xml` (replace `YOUR_API_KEY_HERE`) and, for iOS, call `GMSServices.provideAPIKey("...")` in `ios/Runner/AppDelegate.swift` (see the plugin's README).

---

## 7. App icon and splash screen

### App icon

Platera's in-app logo is drawn in code in `lib/ui/widget/app_logo.dart` (a brand-gradient tile with an icon) – change it there to update the logo on every screen.

The **launcher icon** is the standard Flutter set:

- Android: `android/app/src/main/res/mipmap-*/ic_launcher.png`
- iOS: `ios/Runner/Assets.xcassets/AppIcon.appiconset/`

Easiest way to regenerate all sizes: use the `flutter_launcher_icons` package.

```bash
flutter pub add dev:flutter_launcher_icons
```

`pubspec.yaml`:

```yaml
flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icon/app_icon.png"   # 1024×1024 PNG
  adaptive_icon_background: "#E23744"
  adaptive_icon_foreground: "assets/icon/app_icon_foreground.png"
  remove_alpha_ios: true
```

```bash
dart run flutter_launcher_icons
```

### Splash screen

There are two parts:

1. **Native launch screen** (the first frame while Flutter starts):
   - Android: `android/app/src/main/res/drawable/launch_background.xml` (and `drawable-v21/`) – change the background colour or add a centred image.
   - iOS: `ios/Runner/Base.lproj/LaunchScreen.storyboard` (edit in Xcode).
   - Or generate both with the `flutter_native_splash` package.
2. **Flutter splash** – `lib/ui/screens/splash.dart` shows the logo, and `lib/controllers/splash_controller.dart` decides how long it stays and where it goes next:

```dart
void timer() {
  _timer = Timer(const Duration(seconds: 2), () { // change the duration here
    navigateToLoginScreen();
  });
}

void navigateToLoginScreen() {
  Get.offAllNamed(RoutePath.welcome); // or skip straight to RoutePath.login
}
```

---

## 8. Build a release

### Android (APK / App Bundle)

1. Create an upload keystore (once):

   ```bash
   keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA \
     -keysize 2048 -validity 10000 -alias upload
   ```

2. Create `android/key.properties` (already read by `android/app/build.gradle.kts`; keep it out of git):

   ```properties
   storePassword=<your store password>
   keyPassword=<your key password>
   keyAlias=upload
   storeFile=/Users/you/upload-keystore.jks
   ```

   Without this file, release builds fall back to the debug key (fine for testing, not for the Play Store).

3. Build:

   ```bash
   flutter build apk --release          # build/app/outputs/flutter-apk/app-release.apk
   flutter build appbundle --release    # build/app/outputs/bundle/release/app-release.aab (Play Store)
   ```

### iOS (IPA)

1. In Xcode (`ios/Runner.xcworkspace`) set your **Team** and **Bundle Identifier** under *Signing & Capabilities*.
2. Build:

   ```bash
   flutter build ipa --release   # build/ios/ipa/*.ipa
   ```

3. Upload with **Transporter** or Xcode → *Organizer* → *Distribute App*.

Bump the version before every store upload in `pubspec.yaml`:

```yaml
version: 1.0.1+2   # versionName+buildNumber
```

---

## 9. FAQ

**Does Platera include a backend or admin panel?**
No. It is a front-end UI kit with mock data. Connect any backend (REST, Firebase, Supabase, GraphQL) using the pattern in section 6.

**Why does a language switch return to the Profile tab?**
Screens keep text that was read when they were built, so `LanguageController.change()` closes every screen and rebuilds them in the new language, then reopens Home on the Profile tab.

**Where are all the texts?**
English: `lib/constants/string.dart`. Hindi: `lib/core/localization/hi.dart`. Search for a visible English sentence to find its key.

**Can I ship the demo food photos?**
No. They are Unsplash placeholders loaded over the internet (`lib/constants/images.dart`) and nothing is bundled. Replace them with your own photos (as URLs from your API, or as assets with `Image.asset`) before you publish.

**The map is blank.**
Add your Google Maps API key (section 6) and enable *Maps SDK for Android / iOS* in Google Cloud.

**I see analyzer warnings after my changes.**
Run `flutter analyze` – the original project has 0 issues, so anything listed comes from the new code.

---

Get the full Platera source code (60+ screens, light/dark, English/हिंदी, GetX) on Codester: https://www.codester.com/items/75538/platera-food-delivery-app-ui-kit-for-flutter
