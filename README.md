# 🧩 Breeze - Block Puzzle Game

[![Flutter](https://img.shields.io/badge/Built%20with-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-green?style=for-the-badge)](https://flutter.dev/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

**Breeze** is a modern, captivating, and relaxing block puzzle game built using **Flutter**. Designed with smooth animations, intuitive drag-and-drop mechanics, and a clean user interface, Breeze offers an engaging brain-training experience for players of all ages.

---

## 🌟 Key Features

- 🎮 **Intuitive Gameplay:** Drag and drop various block shapes onto the grid to form complete rows or columns and clear them.
- 🎨 **Minimalist & Modern UI:** Visually pleasing aesthetics with smooth UI transitions and soothing color palettes.
- ⚡ **High Performance:** Smooth 60 FPS performance built on Flutter's high-performance rendering engine.
- 📱 **Cross-Platform:** Optimized for both Android and iOS devices with responsive grid layouts across different screen sizes.
- 🏆 **Score Tracking:** Local high score persistence to challenge your personal best with every session.
- 🧩 **Diverse Block Shapes:** A wide variety of block patterns to test logic, spatial awareness, and strategy.

---

## 🛠️ Tech Stack

- **Framework:** [Flutter](https://flutter.dev/) (Dart)
- **Target Platforms:** Android, iOS
- **Architecture:** Clean & modular Flutter project structure
- **Build System:** Gradle (Kotlin DSL for Android configuration)

---

## 📁 Project Structure

```text
breeze-puzzle-game/
├── android/               # Native Android configuration & build scripts
├── assets/                # Game graphics, block assets, and UI images
├── lib/                   # Flutter source code (UI, Game Logic, Models)
│   ├── main.dart          # Application entry point
│   ├── game/              # Grid logic, block generation, score engine
│   └── screens/           # Main menu, game board, game over overlays
├── analysis_options.yaml  # Dart static analysis configuration
└── pubspec.yaml           # Dependencies and asset management
