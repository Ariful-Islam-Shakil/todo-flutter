# 📝 Flutter To-Do App

A simple **To-Do list application** built with **Flutter 3.35.7**.
This app allows users to **add, complete, delete, and persist tasks** locally on the device.

---

## **📌 Features**

* Add tasks
* Mark tasks as complete/incomplete
* Delete tasks
* Tasks are **saved permanently** using `SharedPreferences`
* Simple and clean UI

---

## **🛠️ Prerequisites**

Before running the project, make sure you have:

| Tool                      | Version                     |
| ------------------------- | --------------------------- |
| Flutter                   | 3.35.7                      |
| Dart                      | 3.9.2                       |
| Android Studio            | 2025.2                      |
| Android SDK               | 36.1.0 (Build Tools 36.1.0) |
| macOS                     | 15.5+                       |
| SharedPreferences package | ^2.5.3                      |

Optional for iOS development:

* Xcode (for iOS builds)
* CocoaPods

---

## **📂 Project Structure**

```
lib/
  main.dart          # Entry point
  models/
    todo.dart        # Task model
  screens/
    home_screen.dart # Main screen UI
  widgets/           # (Optional) custom widgets
```

---

## **⚙️ Project Setup**

1. **Clone the project**

```bash
git clone <your-repo-url>
cd todo_app
```

2. **Install dependencies**

```bash
flutter pub get
```

3. **Run the project on an emulator or device**

```bash
flutter run
```

* Use **hot reload** to see changes instantly.

---

## **📱 Build APK for Android**

1. **Build release APK**

```bash
flutter build apk --release
```

2. **APK Location**

```
build/app/outputs/flutter-apk/app-release.apk
```

---

## **📲 Install APK on Android Phone**

1. Enable **Install unknown apps** on your phone:

    * Settings → Security → Install unknown apps → enable for the app used to open the APK (Files, Chrome, etc.)

2. Transfer `app-release.apk` to your phone

    * Via USB, Email, Google Drive, or other file transfer method

3. Open APK and tap **Install**

4. After installation, tap **Open** to launch the app

Optional: disable **Install unknown apps** after installing for security.

---

## **⚡ Usage**

1. Open app
2. Enter task in the input field
3. Tap **Add**
4. Check/uncheck to mark complete/incomplete
5. Tap **Delete** icon to remove a task
6. Tasks are automatically saved and reloaded on app restart

---

## **📦 Packages Used**

* [`shared_preferences`](https://pub.dev/packages/shared_preferences) — for persistent local storage

---

## **📝 Notes**

* Tested on Flutter 3.35.7, macOS 15.5, Android SDK 36.1.0
* Compatible with any Android device running Android 8.0+

---

I can also **enhance this README with screenshots of the app UI**, so anyone opening the project will immediately see what it looks like.

Do you want me to do that next?
