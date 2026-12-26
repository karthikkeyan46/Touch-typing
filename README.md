# Type & Tune

### Practice typing. Improve your speed. Track your progress.

**Type & Tune** is a lightweight, browser-based typing tutor and speed-testing application designed to help users improve typing speed, accuracy, and consistency through guided lessons, typing practice, timed tests, and performance analytics.

Built with **HTML, CSS, and Vanilla JavaScript**, it runs directly in the browser without requiring a backend or user account. It also supports offline usage through browser storage and a Service Worker.

---

## Features

### Currently Available

- **Typing Lessons** – 26 structured lessons to develop touch-typing skills.
- **Typing Practice** – Practice with predefined text passages.
- **Speed Tests** – Measure typing performance through timed tests.
- **Custom Text Practice** – Upload your own text files for practice.
- **Finger Guide** – Learn proper keyboard finger positioning.
- **Performance Analytics** – Track WPM, CPM, accuracy, mistakes, and typing progress.
- **Progress Tracking** – View typing history and performance statistics.
- **Themes** – Customize the application's appearance.
- **Data Management** – Export and import typing records.
- **Offline Support** – Access the application using cached resources.

### Planned Features

The following features are under development:

- Music Player
- Lyrics Typing
- Interactive Typing Games
- Additional difficulty levels
- Enhanced mobile typing experience
- Improved accessibility and user experience

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Typing engine and application logic |
| IndexedDB | Store typing test history |
| LocalStorage | Save preferences and progress |
| Service Worker | Offline support and asset caching |
| Cache Storage | Store application resources |

**Architecture:** Frontend-only, dependency-free web application.

---

## Project Structure

```text
type-and-tune/
│
├── index.html       # Main application page
├── style.css        # Application styles and themes
├── data.js          # Lessons, keyboard maps and themes
├── storage.js       # Data storage and management
├── analytics.js     # Progress and statistics
├── app.js           # Typing engine and application logic
├── sw.js            # Service Worker and offline caching
├── manifest.json    # Web app configuration
│
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/type-and-tune.git
```

### 2. Open the project

```bash
cd type-and-tune
```

### 3. Run the application

Open `index.html` in your browser.

For testing Service Worker and offline functionality, run the project through a local development server, such as the VS Code Live Server extension.

---

## How It Works

1. Choose a typing lesson, practice session, or timed test.
2. Type the displayed text using your keyboard.
3. The typing engine evaluates your input.
4. View your typing speed, accuracy, and mistakes.
5. Your test results are saved locally in the browser.
6. Review your progress through the analytics dashboard.

### Performance Metrics

| Metric | Description |
|---|---|
| WPM | Words Per Minute |
| CPM | Characters Per Minute |
| Accuracy | Percentage of correct characters |
| Mistakes | Incorrect typing attempts |
| Gross WPM | Typing speed before error adjustment |

---

## Data & Privacy

Type & Tune currently works without a backend or account system.

- Typing history is stored in IndexedDB.
- Preferences and progress are stored in LocalStorage.
- Application resources are cached for offline access.
- Data remains within the browser profile unless exported or otherwise shared by the user.

**Note:** Clearing browser site data may remove locally stored progress and history. Export your data regularly if you want to keep a backup.

---

## Development Roadmap

- [x] Core typing engine
- [x] 26 structured typing lessons
- [x] Timed typing tests
- [x] Custom text practice
- [x] Finger positioning guide
- [x] Performance analytics
- [x] Local data storage
- [x] Theme customization
- [x] Offline support
- [ ] Music Player
- [ ] Lyrics Typing
- [ ] Typing Games
- [ ] Improved mobile experience
- [ ] Performance and accessibility improvements

---

## Future Vision

The goal of Type & Tune is to bring typing practice, music, interactive challenges, and performance tracking together in one simple application.

The project will continue evolving with a focus on speed, usability, accessibility, and a better learning experience.

---

## Author

**K. Karthikeyan**

MCA Graduate | Aspiring Software Developer

- GitHub: [@karthikkeyan46](https://github.com/karthikkeyan46)
- LinkedIn: [Karthikeyan K.](https://linkedin.com/in/karthikeyan-k-he-him)

---

*Built with curiosity, consistency, and a passion for improving the typing experience.*

**Type & Tune — Type Better. Get Faster.**
