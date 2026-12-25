<div align="center">

# CineVault — Movie Organizer Desktop App (`Python 3` + `PyQt5` + `SQLite3`) & Interactive Web Showcase

**Multi-Profile Desktop Cinema Organizer Featuring Anti-Jitter Qt Avatar Animations, Dynamic QSS State Shadows, Optional Per-Profile Security, Transactional SQLite Cleanup & a Static Companion Showcase**

[![Interactive Showcase](https://img.shields.io/badge/WEB_SHOWCASE-abdulqader--alshihabi.github.io/Movie--Organizer-F43F5E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://abdulqader-alshihabi.github.io/Movie-Organizer-Desktop-App/)
[![Python](https://img.shields.io/badge/Python_3.10%2B-PyQt5_%26_SQLite3-3B82F6?style=for-the-badge&logo=python&logoColor=white)](#desktop--companion-architecture)
[![UI Engine](https://img.shields.io/badge/6_Qt_Designer_.ui_Forms-QPropertyAnimation-F59E0B?style=for-the-badge)](#qt5-animation--relational-mechanics)

[Launch Web Showcase](https://abdulqader-alshihabi.github.io/Movie-Organizer-Desktop-App/) &nbsp;|&nbsp; [Desktop Problems Solved](#desktop--data-engineering-problems-solved) &nbsp;|&nbsp; [Architecture](#desktop--companion-architecture) &nbsp;|&nbsp; [Qt Mechanics & Schema](#qt5-animation--relational-mechanics) &nbsp;|&nbsp; [Extensibility](#extensibility-paths)

---

| System Dimension | Verified Implementation | Engineering Highlight |
| :--- | :--- | :--- |
| **Desktop Runtime** | `Python 3`, **`PyQt5 >= 5.15.0`**, **`SQLite3` (`movies.db`)** | Native Qt event-loop UI (`818`-line `movie_organizer.py` — **zero Flask** dependency) |
| **UI Form Layer** | `6` Qt Designer `.ui` XML templates (`PyQt5.uic.loadUi`) | Dark cinema QSS styling across profile picker, password prompts & carousel |
| **Profile Auth & Safety** | `AuthManager` (`hashlib.sha256`), `EditProfileDialog` | Optional 1-click family access OR password lock + rollback-safe user deletion |
| **Custom Qt Cards** | `ClickableProfileCard`, `ClickableMovieCard` (`pyqtSignal`) | Fixed `150x150` anti-jitter container + Netflix-red hover & gold focus shadows |
| **Companion Web Site** | `presentation/` (`index.html`, `style.css`, `script.js`, `QRCode.png`) | Interactive HTML5 catalog showcase, ratings filter & project `presentation.pptx` |

</div>

---

## Visual Catalog Highlights (`movie_posters/` & `presentation/QRCode.png`)

<div align="center">
  <img src="movie_posters/interstellar.jpg" alt="Interstellar Poster" width="120" />
  &nbsp;&nbsp;
  <img src="movie_posters/inception.jpg" alt="Inception Poster" width="120" />
  &nbsp;&nbsp;
  <img src="movie_posters/oppenheimer.jpg" alt="Oppenheimer Poster" width="120" />
  &nbsp;&nbsp;
  <img src="movie_posters/breakingbad.jpg" alt="Breaking Bad Poster" width="120" />
  &nbsp;&nbsp;
  <img src="movie_posters/joker.jpg" alt="Joker Poster" width="120" />
  &nbsp;&nbsp;
  <img src="movie_posters/thewolfofstreet.jpg" alt="The Wolf of Wall Street Poster" width="120" />
</div>

---

## Desktop & Data Engineering Problems Solved

Building a fluid Netflix-style multi-user desktop organizer in Python & PyQt5 surfaces four subtle UI and database challenges: animating card avatars directly inside Qt grid layouts causes jitter across neighboring cards, households need both open 1-click family profiles and locked personal profiles, SQLite without enforced `PRAGMA foreign_keys` leaves orphaned movie rows on user deletion, and compound genres (`Sci-Fi - Drama - Adventure`) break exact SQL filters.

<div align="center">
  <img src="assets/diagrams/diagram-1-problems-solved.png" alt="Four PyQt5 Hover Jitter, Profile Auth, SQLite Cleanup and Multi-Genre Problems Solved" width="100%" />
</div>

1. **Zero-Jitter Qt Hover Animations (`ClickableProfileCard`):** Wraps the animated `avatarBox` (`130x130 -> 144x144`, `QPropertyAnimation` with `QEasingCurve.OutCubic`, `160ms`) inside a fixed **`150x150` `picContainer`** alongside a `QStackedLayout(StackAll)` floating edit overlay (`editOverlay`)—guaranteeing neighbor cards inside the 4-column `profileGrid` never shift by a single pixel on hover.
2. **Dual 1-Click & Password-Protected Profiles (`AuthManager`):** Supports frictionless open family access (`login_without_password` storing `""`) alongside password-protected collections (`PasswordEntryDialog` with `hashlib.sha256`) and dynamic password stripping via `EditProfileDialog`.
3. **Explicit Transactional Cascade (`AuthManager.delete_user`):** Because stock SQLite leaves `PRAGMA foreign_keys = 0`, deletion runs explicitly inside a `commit()/rollback()` transaction (`DELETE FROM movies WHERE user_id=?` -> `DELETE FROM users WHERE id=?`)—preventing orphaned records.
4. **Multi-Genre Parsing & Interactive Web Companion (`get_unique_genres()`, `presentation/`):** Parses compound `' - '` delimited genres for real-time `LIKE` search and 5-way sorting (`Title`, `Year Newest/Oldest`, `Rating High/Low`), paired with a pure HTML5/CSS3/ES6 static web showcase for browsers.

---

## Desktop & Companion Architecture

> [!NOTE]
> **Architecture Stack Transparency:** Despite the historical workspace directory name (`Movie_mange_by_flask`), **Flask is NOT used anywhere** in this repository—the desktop client runs purely on **Python 3 + PyQt5 + SQLite3**, paired with a static **HTML5/CSS3/JS** GitHub Pages showcase in `presentation/`.

<div align="center">
  <img src="assets/diagrams/diagram-2-desktop-architecture.png" alt="Desktop Architecture: 6 Qt Designer XML Views, Python PyQt5 Controllers, SQLite3 movies.db and Static HTML5 Showcase" width="100%" />
</div>

---

## Qt5 Animation & Relational Mechanics

<div align="center">
  <img src="assets/diagrams/diagram-3-qt-ui-mechanics.png" alt="Qt5 Custom Signals, unpolish/polish QSS States, and Verified SQLite Schema" width="100%" />
</div>

- **Dynamic QSS Property Re-Evaluation:** `ClickableMovieCard` (`155x235`) and `ClickableProfileCard` mutate dynamic widget properties (`[hovered]`, `[selected="true"]`) and invoke Qt's `style().unpolish()` / `style().polish()` cycle alongside `QGraphicsDropShadowEffect` to transition instantaneously between dark idle borders, crimson hover highlights, and gold active selection halos.
- **Looping Multi-Session Architecture (`main()`):** A top-level session state loop switches cleanly between `ProfileSelectionDialog.exec_()` and `MovieCarousel` so signing out returns smoothly to profile selection with zero orphan windows.
- **Database Reality (`db..py` & `movies.db`):** `users` (`id`, `password`, `fullname`, `email`, `created_at`, `profile_pic`, `remember_token`) links one-to-many with `movies` (`id`, `title`, `genre`, `year`, `rating`, `poster`, `user_id`).
- **Demo Data:** `movies.db` contains fictional demo accounts created for a university project.

---

## Extensibility Paths

<div align="center">
  <img src="assets/diagrams/diagram-4-extensibility-seams.png" alt="Four Modular Extension Seams Across Qt Designer UI, AuthManager, Async Posters and Web Showcase" width="100%" />
</div>

- **Runtime Dialog Extension:** `EditProfileDialog` demonstrates form reuse by loading `register.ui` via `PyQt5.uic.loadUi` and injecting `removePassBtn` / `deleteBtn` programmatically at runtime.
- **Auth & Media Upgrade Paths:** Swap `AuthManager.hash_password()` cleanly from SHA-256 to salted `argon2`/`bcrypt`, enable `PRAGMA foreign_keys = ON`, or attach a `QThread` TMDB poster fetcher directly into `movies.poster`.

<div align="center">
  <img src="presentation/QRCode.png" alt="QR Code Linking to CineVault Interactive Web Presentation" width="130" />
  <p><em>Scan or visit the live interactive web presentation.</em></p>
</div>

<div align="center">

[Open Web Showcase](https://abdulqader-alshihabi.github.io/Movie-Organizer-Desktop-App/) &nbsp;|&nbsp; [Portfolio](https://abdulqader-alshihabi.github.io/) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/abdulqader-alshihabi-859b19260/) &nbsp;|&nbsp; Built by **Abdulqader Alshihabi**

</div>
