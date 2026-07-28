# Translator App

A clean, minimal iOS app for translating text between 25 languages — fully on-device using Google's ML Kit Translate.

![Platform](https://img.shields.io/badge/platform-iOS-lightgrey)
![Language](https://img.shields.io/badge/language-Swift-orange)
![Framework](https://img.shields.io/badge/UIKit-blue)

## Features

- 🌍 Translate between 25 languages, including English, Spanish, French, 
  German, Urdu, Hindi, Arabic, Chinese, Japanese, Russian, Korean, Turkish, 
  Hebrew, and more
- 📴 **On-device translation** — powered by Google ML Kit, works offline 
  after the language model is downloaded once


## Tech Stack

- **Swift** + **UIKit**
- **[Google ML Kit Translate](https://developers.google.com/ml-kit/language/translation)** for on-device text translation
- CocoaPods for dependency management
- Storyboard-based UI with programmatic gesture handling

## How It Works

1. Tap the source/target language labels to open the language picker
2. Enter text in the input field
3. Tap **Translate**
4. ML Kit downloads the language model if needed, then translates on-device
5. View the result in the output card

## Getting Started

1. Clone the repo
```bash
   git clone https://github.com/SaraSamreen/TranslatorApp.git
```
2. Install dependencies
```bash
   pod install
```
3. Open `TranslatorApp.xcworkspace` in Xcode
4. Build and run on simulator or device

## Screenshots
<img src="launch.png" width="200"> <img src="input.png" width="200"> <img src="translated.png" width="200">
