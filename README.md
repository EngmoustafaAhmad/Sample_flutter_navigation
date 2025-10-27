# sample

A new Flutter project.

## Getting Started

📱 Flutter Navigation – Passing Data Example

This is a simple Flutter example demonstrating how to navigate between screens and pass data using Navigator.push. It is a beginner-friendly implementation meant to clarify the concept of data transfer between pages in Flutter apps.

🚀 Features

✅ Navigate between screens
✅ Pass data from one screen to another
✅ Clean and easy-to-understand code
✅ Beginner-friendly structure

📂 Project Structure
lib/
│
├── main.dart
├── home_page.dart
└── second_page.dart

🛠️ How It Works

Navigator.push is used to move to the second screen.

Data is passed through the constructor of the destination screen.

The destination screen receives and displays the data.

✅ Code Example
Sending Data (HomePage)
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => SecondPage(data: "Hello from Home Page!"),
  ),
);

Receiving Data (SecondPage)
final String data;

SecondPage({required this.data});

▶️ Getting Started
Prerequisites

Before running this project, make sure you have:

Flutter SDK installed ✅

Android Studio or VSCode ✅

Emulator or physical device ✅

Run the App

Use the following commands:

flutter pub get
flutter run

📸 Demo

Data passed from HomePage ➝ displayed in SecondPage.

🎯 Purpose

This project is mainly for learning and educational purposes. It explains the fundamentals of navigation and parameter passing in Flutter apps.

🤝 Contributions

Pull requests are welcome. Feel free to open issues for enhancements or bugs.

📄 License

This project is licensed under the MIT License.

👨‍💻 Author

Eng. Moustafa Ahmed
Flutter Developer | Software Engineer
🔗 LinkedIn: <https://www.linkedin.com/in/moustafa-flutter-developer-7a8573322>

🌐 GitHub: <https://github.com/EngmoustafaAhmad>

💬 Telegram Community: <https://t.me/FlutterDeveloper_Community>