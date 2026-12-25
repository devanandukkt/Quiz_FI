
<div>

# 🎯 QuizFi

**Create, share, and challenge your friends with AI-powered quizzes anytime, anywhere.**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.5.3+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20Powered-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://aistudio.google.com/)
[![Hive](https://img.shields.io/badge/Hive-Local%20Storage-FF6F00?style=for-the-badge)](https://docs.hivedb.dev/)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Desktop%20%7C%20Web-brightgreen?style=for-the-badge)](#supported-platforms)

</div>

---

## 📋 Table of Contents

- [About QuizFi](#-about-quizfi)
- [Key Features](#-key-features)
- [System Architecture & Multiplayer Flow](#-system-architecture--multiplayer-flow)
- [Scoring Formula](#-scoring-formula)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [How to Play Multiplayer](#-how-to-play-multiplayer)
- [Building for Release](#-building-for-release)
- [Security Recommendations](#-security-recommendations)
- [Team](#-team)
- [License](#-license)

---

## 📖 About QuizFi

**QuizFi** is a cross-platform Flutter quiz application that combines **generative AI** with **real-time local multiplayer**. Whether you're studying solo or hosting a live trivia session with friends over a mobile hotspot or Wi-Fi network, QuizFi dynamically generates custom multiple-choice questions using the **Google Gemini API** and tracks scores, accuracy, and response times in real time.

---

## ✨ Key Features

### ⚡ Quick Play (Single Player)
- Generate custom quizzes on **any topic** using Google Gemini (`gemini-3.5-flash-lite`).
- Configure **Difficulty** (`Easy`, `Medium`, `Hard`), **Question Count** (`1–10`), and **Per-Question Timer** (`5`, `10`, `15`, or `20` seconds).
- Interactive **circular countdown timer** with automatic skip handling and instant color-coded answer feedback.
- Detailed post-game scoreboard with circular progress indicators for **Correct**, **Wrong**, **Skipped**, and **Time Taken**.

### 🏠 Create Room (Host / Server)
- Spins up a local TCP **`ServerSocket` on port `3000`** bound to the host device's Wi-Fi/hotspot IP address.
- **Lobby Management:** Live list of connected players displaying their name, avatar, and IP address, with the ability to remove players before starting.
- **Synchronized Quiz Broadcast:** Generates questions via Gemini and broadcasts the entire question bank and quiz settings simultaneously to all connected clients.
- **Live Leaderboard:** Tracks incoming player scores via **Hive** local database, ranks players in real time, and lets the host **capture and share a screenshot** of the final leaderboard.

### 🎮 Join Room (Client)
- Connects directly to the Host's IP address on port `3000` using Dart TCP `Socket`.
- Displays a waiting lobby until the host initiates the quiz.
- Streams real-time progress updates (`correct`, `wrong`, `skipped`, `elapsed time`) back to the host after each question and upon completion.
- Individual client scoreboard with quick navigation back to the waiting room for the next round.

### 🎨 Profile, Customization & Support
- **Persistent User Profile:** Stores username, selected avatar (9 custom avatars), and theme preference locally using `shared_preferences`.
- **Light & Dark Themes:** Dynamic theme switcher in the navigation drawer.
- **In-App Support & Feedback:** Built-in expandable FAQ covering common network and API issues, plus one-tap email support (`gctprojectteam1@gmail.com`).

---

## 🏗 System Architecture & Multiplayer Flow

QuizFi uses a lightweight **Client–Server TCP Socket architecture** over a local area network (Wi-Fi or Host Hotspot) with no external backend required for multiplayer sync.

```text
┌─────────────────────────────────────────┐
│             HOST (Server)               │
│  1. Binds ServerSocket on <IP>:3000     │
│  2. Calls Google Gemini API             │
│  3. Stores Players & Scores in Hive     │
└───────────────────┬─────────────────────┘
                    │
        Local Wi-Fi / Hotspot (TCP)
                    │
      ┌─────────────┼─────────────┐
      ▼             ▼             ▼
┌───────────┐ ┌───────────┐ ┌───────────┐
│  Player 1 │ │  Player 2 │ │  Player N │
│  (Client) │ │  (Client) │ │  (Client) │
└───────────┘ └───────────┘ └───────────┘
```


### Wire Protocol (Port `3000`)

| Direction | Payload Format | Description |
| --- | --- | --- |
| **Client → Server** | `<Name>:<AvatarID>` | Registers player in the host's lobby and Hive box. |
| **Server → Client** | `connected to server` | Confirms lobby admission. |
| **Server → Clients** | `Q<Questions>|<TotalQuestions>|<Duration>` | Broadcasts generated quiz and timer settings. |
| **Client → Server** | `<Duration>:<Correct>:<Wrong>:<Skipped>:<ElapsedSec>:<IP>` | Sends live score updates after every question/skip. |

---

## 🧮 Scoring Formula

Both single-player and multiplayer scoreboards reward **accuracy** and **speed** while applying a small penalty for wrong answers:

$$\text{Score} = \frac{(\text{Correct} \times 1 - \text{Wrong} \times 0.25) \times (\text{Duration} \times N - \text{Time}_{\text{elapsed}}) \times 100}{N \times \text{Duration} \times N}$$

Where:

* $N$ = Total number of questions
* $\text{Duration}$ = Seconds allowed per question
* $\text{Time}_{\text{elapsed}}$ = Total time taken by the player (in seconds)

---

## 🛠 Tech Stack

| Category | Packages / Tools |
| --- | --- |
| **Framework** | Flutter (Dart SDK `^3.5.3`) |
| **AI Integration** | Google Gemini REST API (`gemini-3.5-flash-lite`), `http`, `flutter_gemini: ^2.0.5` |
| **Configuration** | `flutter_dotenv: ^6.0.2` |
| **Networking** | `dart:io` (`ServerSocket`, `Socket`), `network_info_plus: ^6.1.3` |
| **Local Storage** | `hive: ^2.2.3`, `hive_flutter: ^1.1.0`, `shared_preferences: ^2.3.3` |
| **UI & Media** | `flutter_svg`, `lottie`, `circular_countdown_timer`, `percent_indicator`, `animated_toggle` |
| **Utilities** | `screenshot`, `share_plus`, `path_provider`, `url_launcher`, `back_pressed` |
| **Code Gen & Icons** | `hive_generator`, `build_runner`, `flutter_launcher_icons` |

---

## 📂 Project Structure

```text
devanandukkt-quiz_fi/
├── android/                          # Android native config & manifest
├── assets/
│   ├── animations/                   # Lottie animations (game.json)
│   ├── fonts/                        # Custom typography (Paul.ttf)
│   └── images/                       # SVGs, avatars, and team portraits
├── lib/
│   ├── main.dart                     # App entry point, .env loader & Gemini init
│   ├── themes/
│   │   └── dark.dart                 # Light/Dark color palette & theme helper
│   └── pages/
│       ├── homepage.dart             # Onboarding screen & SharedPreferences setup
│       ├── menupage.dart             # Main menu & drawer (avatar, theme, rename, logout)
│       ├── loadingpage.dart          # Shared loading, error & exit dialogs
│       ├── about_us.dart             # Auto-scrolling team & project info page
│       ├── feedback.dart             # Troubleshooting FAQ & email support
│       ├── quickplay/
│       │   ├── generation.dart       # Topic, difficulty, timer & Gemini API call
│       │   ├── singleplay.dart       # Single-player quiz runner
│       │   └── singlescore.dart      # Single-player results scoreboard
│       ├── server/
│       │   ├── createroom.dart       # TCP ServerSocket host lobby & kick controls
│       │   ├── roomsettings.dart     # Host quiz setup & Gemini broadcast
│       │   ├── hive_manager.dart     # Hive Player model & database operations
│       │   ├── hive_manager.g.dart   # Generated Hive TypeAdapter
│       │   └── progresslist.dart     # Live leaderboard & screenshot share
│       └── client/
│           ├── joinroom.dart         # IP input & TCP Socket connection
│           ├── waitingroom.dart      # Client waiting lobby
│           ├── clientplay.dart       # Multiplayer quiz runner with live sync
│           └── clientscore.dart      # Individual client scoreboard
├── pubspec.yaml                      # Dependencies, assets & font configuration
└── README.md                         # Project documentation

```

---

## 🚀 Getting Started

### Prerequisites

* **Flutter SDK** (Dart `^3.5.3` or newer)
* **Android Studio** or **VS Code** with the Flutter extension
* A **Google Gemini API Key** from [Google AI Studio](https://aistudio.google.com/)

### Installation

1. **Clone the repository**
```bash
git clone [https://github.com/devanandukkt/quiz_fi.git](https://github.com/devanandukkt/quiz_fi.git)
cd quiz_fi

```


2. **Install dependencies**
```bash
flutter pub get

```


3. **Set up environment variables**
Create a `.env` file in the root directory (next to `pubspec.yaml`):
```env
GEMINI_API_KEY=your_gemini_api_key_here

```


> **Note:** Ensure `.env` is listed in your `.gitignore` file so your API key is never committed to version control.


4. **Run the application**
```bash
flutter run

```



---

## 📱 How to Play Multiplayer

1. **Host Device:** Turn on your **Mobile Hotspot** (or connect all devices to the same Wi-Fi network).
2. Open QuizFi and tap **Create Room**. Note the **IP address** displayed on screen.
3. **Player Devices:** Connect to the host's hotspot/Wi-Fi, open QuizFi, tap **Join Room**, and enter the host's IP address.
4. Once all players appear in the host's lobby, the host taps **Start**, configures the topic/difficulty/duration, and launches the quiz.
5. The host tracks live scores on the **Leaderboard** and can share the final standings as an image using the share button.

---

## 📦 Building for Release

To generate a release APK for Android:

```bash
flutter clean
flutter pub get
flutter build apk --release

```

The output APK will be located at:

```text
build/app/outputs/flutter-apk/app-release.apk

```

---

## 🔐 Security Recommendations

Before publishing or making the repository public:

* **Remove hardcoded API keys:** `lib/pages/quickplay/generation.dart` and `lib/pages/server/roomsettings.dart` should load the key dynamically using `dotenv.env['GEMINI_API_KEY']` rather than hardcoded strings.
* **Revoke exposed keys:** Rotate any API keys that were previously committed to Git history.
* **Ignore `.env`:** Run `git rm --cached .env` if `.env` was ever previously tracked by Git.

---

## 👥 Team

| Name | Role |
| --- | --- |
| **Devanandu K.K.T** | Backend Developer |
| **Rashid K.P** | UI Designer |
| **Fadhi** | UI Designer |

📩 **Support / Contact:** [gctprojectteam1@gmail.com](https://www.google.com/search?q=mailto%3Agctprojectteam1%40gmail.com)

---

## 📄 License

This project is open for educational and personal use. For commercial use or contributions, feel free to open an issue or reach out to the team.
