# CryptoTracker 🚀

A modern Android application to track real-time cryptocurrency prices using the CoinGecko API. Built with the latest Android development practices and libraries.

## ✨ Features
- **Real-time Price Tracking:** Get live updates on top cryptocurrencies.
- **Detailed Insights:** View coin symbols, current prices (in ₹), and 24h price changes.
- **Dynamic UI:** Clean and responsive list using `RecyclerView` and `ListAdapter`.
- **Error Handling:** Graceful handling of network errors and API rate limits.
- **Edge-to-Edge Support:** Immersive user experience with modern system bar handling.

## 🛠 Tech Stack
- **Language:** [Kotlin](https://kotlinlang.org/)
- **Architecture:** MVVM (Model-View-ViewModel)
- **Networking:** [Retrofit](https://square.github.io/retrofit/) & [Gson](https://github.com/google/gson)
- **Image Loading:** [Glide](https://github.com/bumptech/glide)
- **Concurrency:** [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html) & [Flow](https://kotlinlang.org/docs/flow.html)
- **Jetpack Components:**
    - ViewModel
    - ViewBinding
    - Lifecycle-aware components
- **UI:** XML Layouts with `ConstraintLayout` and Material Design 3.

## 📸 Screenshots
| Main Screen | Loading State | Error State |
| :---: | :---: | :---: |
| ![Main Screen](<img width="300" height="360" alt="image" src="https://github.com/user-attachments/assets/7d63e22d-83d1-4b8b-b6e4-c7512b759559" />
) | ![Loading](https://via.placeholder.com/200x400?text=Loading+State) | ![Error](https://via.placeholder.com/200x400?text=Error+State) |
*(Replace these placeholders with actual screenshots from the `screenshots/` folder)*

## 🏗 Project Structure
```text
com.aman.cryptotracker
├── adapters       # RecyclerView adapters (ListAdapter)
├── api            # Retrofit instance and API interface
├── models         # Data classes for API response
├── repository     # Data handling logic
├── viewmodels     # ViewModels and UI State classes
└── MainActivity   # Main entry point
```

## 🚀 Getting Started
1. Clone the repository.
2. Open in **Android Studio Jellyfish** (or newer).
3. Sync Gradle and run the app on an emulator or physical device.

---
Developed with ❤️ by Aman
