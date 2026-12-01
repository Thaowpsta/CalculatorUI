# Calculator UI 🧮

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-blue.svg)](https://kotlinlang.org/)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-24-orange.svg)](https://developer.android.com/about/versions/nougat)
[![DEPI](https://img.shields.io/badge/Program-DEPI-red.svg)](https://depi.gov.eg/)

An Android Calculator User Interface layout developed as an assignment for the **Digital Egypt Pioneers Initiative (DEPI)** Android Development track.

---

## 📌 Project Overview

This repository contains the layout and UI implementation for a modern, dark-themed Calculator app. The layout is designed using XML with a clean design hierarchy, custom drawables, and proportional button scaling using nested `LinearLayout` weight configurations.

---

## ✨ Features & UI Highlights

- **Dark Theme Design:** High-contrast layout with a sleek black background and high legibility text.
- **Display Screen:** Dedicated result preview text field (`EditText`) for expression/number input.
- **Keypad Layout:**
  - **Digits:** `0` through `9` and decimal point (`.`)
  - **Basic Operators:** Multiplication (`*`), Division (`/`)
  - **Special Controls:** Percent (`%`), Parentheses `(` and `)`, Plus/Minus (`+/-`), Clear (`C`), and Equals (`=`)
- **Custom Button Styling:** Rounded corner buttons utilizing custom XML shape drawables (`rounded_button.xml` for accent orange and `rounded_button_white.xml` for neutral white).

---

## 🛠️ Tech Stack & Requirements

| Component | Specification |
| :--- | :--- |
| **Language** | Kotlin |
| **UI Design** | Android XML Layouts |
| **Min SDK** | 24 (Android 7.0 Nougat) |
| **Target SDK** | 34 (Android 14) |
| **Build System** | Gradle (Kotlin DSL - `build.gradle.kts`) |
| **IDE** | Android Studio |

---

## 📂 Project Structure

```text
CalculatorUI/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/calculator_ui/
│   │       │   └── MainActivity.kt           # Main Activity setup
│   │       ├── res/
│   │       │   ├── drawable/
│   │       │   │   ├── rounded_button.xml    # Accent orange button background
│   │       │   │   └── rounded_button_white.xml # White button background
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml     # Main Calculator UI XML Layout
│   │       │   └── values/
│   │       │       ├── colors.xml            # Color palette
│   │       │       └── strings.xml           # App string resources
│   │       └── AndroidManifest.xml
│   └── build.gradle.kts                      # App level build configuration
├── build.gradle.kts                          # Project level build configuration
└── README.md
```

---

## 🚀 How to Run

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/CalculatorUI.git
   cd CalculatorUI
   ```

2. **Open in Android Studio:**
   - Launch **Android Studio**.
   - Select **Open** and navigate to the project root directory.

3. **Build & Run:**
   - Wait for Gradle sync to complete.
   - Select an Android Emulator or connected physical device (Android 7.0 / SDK 24 or higher).
   - Click **Run** (`Shift + F10` or the Play button).

---

## 🎓 DEPI Context

This project was built as part of the **Digital Egypt Pioneers Initiative (DEPI)** - Android Mobile Application Development course, demonstrating proficiency in Android layout design, weight distribution, XML drawables, and view structures.
