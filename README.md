# 🏛️ Campus Navigation Helper

**Campus Navigation Helper** is an Android application for exploring a college campus — the **foundation version** of the project. It sets up the core app architecture and a user authentication system (login & registration) backed by a local SQLite database.

> The feature-complete, refined version lives in its sibling repository:
> 👉 [Sparkling-Campus-Navigation-Helper](https://github.com/ASMmusaffar/Sparkling-Campus-Navigation-Helper) — which extends this foundation with the campus location browser, favorites, and Google Maps integration.

---

## ✨ What's Included (Foundation Version)

- 🔐 **User Authentication** — `LoginActivity` and `RegisterActivity` for user accounts.
- 🗃️ **SQLite Database Layer** — A `DatabaseHelper` class that stores and validates user credentials locally.
- 🏗️ **Core Project Architecture** — Android app scaffold with the required dependencies and permissions (Internet + fine/coarse location) already wired up for map-based features to be added on top.

## 🛠️ Tech Stack

- **Language:** Java
- **Platform:** Android (compileSdk 36, minSdk 24)
- **Storage:** SQLite via `DatabaseHelper`
- **UI:** AndroidX, Material Components, `ConstraintLayout`
- **Maps-ready:** Includes the `com.google.android.gms:play-services-maps` dependency for future map screens.

## 📂 Project Structure

```
app/src/main/java/com/example/campusnavigationhelper/
├── DatabaseHelper.java     # SQLite helper — user accounts
├── LoginActivity.java      # Sign-in screen (launcher)
└── RegisterActivity.java   # Account registration
```

```
app/src/main/res/layout/
├── activity_login.xml
└── activity_register.xml
```

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ASMmusaffar/CampusNavigationHelper.git
   ```
2. Open the project in **Android Studio** and let Gradle sync.
3. Run the app on an emulator or device running **Android 7.0 (API 24)+**.
4. Create an account through the register screen and log in.

## 🔜 Planned (see Sparkling version)

- ✔️ Location list browsing (RecyclerView) — *implemented in the Sparkling version*
- ✔️ Favorites & Google Map view — *implemented in the Sparkling version*

## 📄 License

© 2026 AS Mohammed Musaffar. All rights reserved.
