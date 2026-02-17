# PinjamKelas Mobile

A Flutter-based mobile application for class scheduling and resource management.

## Overview

PinjamKelas is a mobile app that helps users manage class borrowing and scheduling. Built with Flutter for cross-platform support (iOS and Android).

## Prerequisites

Before you begin, ensure you have the following installed:

- **Flutter SDK** (v3.0 or higher) - [Install Flutter](https://flutter.dev/docs/get-started/install)
- **Dart SDK** (comes with Flutter)
- **Android Studio** or **Xcode** (for emulator/simulator)
  - Android SDK API level 21 or higher
  - iOS deployment target 11.0 or higher
- **Git**

## Project Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Rezdblz/2026-PinjamKelas-Mobile.git
cd 2026-PinjamKelas-Mobile
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Setup Environment

Create a `.env` file in the project root (if needed):

```bash
# Copy example environment file if available
cp .env.example .env
```

## Getting Started

### Run the App

#### On Emulator/Simulator

```bash
# List available devices
flutter devices

# Run on a specific device
flutter run -d <device_id>

# Or run on default device
flutter run
```

#### On Physical Device

1. Connect your device via USB
2. Enable USB Debugging (Android) or Developer Mode (iOS)
3. Run: `flutter run`

### Build Release

#### Android

```bash
flutter build apk --release
```

Or for Android App Bundle:

```bash
flutter build appbundle --release
```

#### iOS

```bash
flutter build ios --release
```

## Project Structure

```
lib/
├── main.dart              # App entry point
├── models/                # Data models
├── screens/               # UI screens
├── widgets/               # Reusable widgets
├── services/              # API and business logic
├── utils/                 # Helper functions
└── constants/             # App constants
```

## Available Scripts

```bash
# Run tests
flutter test

# Analyze code
flutter analyze

# Format code
flutter format .

# Get code coverage
flutter test --coverage

# Clean build
flutter clean
```

## Tech Stack

- **Framework**: Flutter 3.0+
- **Language**: Dart
- **State Management**: (To be specified)
- **Backend**: (To be specified)
- **Database**: (To be specified)

## Development Guidelines

- Follow Dart [effective dart](https://dart.dev/guides/language/effective-dart) conventions
- Use meaningful variable and function names
- Write tests for new features
- Keep commits atomic and descriptive
- Run `flutter analyze` before pushing changes

## Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Make your changes and test
3. Push to the branch: `git push origin feature/your-feature`
4. Open a Pull Request to the `develop` branch

## Troubleshooting

### Common Issues

**Flutter not found**
```bash
flutter --version
# If not in PATH, add Flutter SDK to your PATH environment variable
```

**Dependencies issues**
```bash
flutter clean
flutter pub get
```

**Build failures**
```bash
flutter clean
flutter pub get
flutter pub upgrade
```

## Resources

- [Flutter Documentation](https://flutter.dev/docs)
- [Dart Documentation](https://dart.dev/guides)
- [Flutter Best Practices](https://flutter.dev/docs/testing/best-practices)

## Team

- Developed by: Rezdblz

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.