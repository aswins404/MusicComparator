# 🎵 Soundcheck – Playlist Comparator

**Compare your local music playlist with your Spotify library. Find matching songs, missing tracks, duplicates, and different versions — all in one place.**

🌐 **Live Website:** [https://aswins404.github.io/MusicComparator](https://aswins404.github.io/MusicComparator)

---

## ✨ Features

### 🎧 Playlist Comparison
- Compare local music playlists with Spotify exports.
- Support for M3U and M3U8 local playlists.
- Support for Spotify TXT and CSV exports.
- Import multiple playlist files.
- Automatic song matching using title, artist, and duration similarity.

### 📊 Comparison Dashboard
- Overview of playlist statistics.
- View matched songs.
- Find songs missing from Spotify.
- Find songs missing from your local playlist.
- Identify duplicate songs.
- Detect different versions.
- Generate synchronization reports.

### 🔍 Smart Match Review
- Automatically identify possible matches.
- Review uncertain matches manually.
- Confirm whether two songs are identical.
- Mark songs as different versions.
- Mark songs as not found.
- Manually pair songs from either playlist.

### 🧠 Match Memory
- Export Match Memory as JSON.
- Import previously exported Match Memory.
- Preserve manually confirmed matches.
- Carry automatic matches and rejected pairs between sessions.
- Preserve songs marked as not found.

**Important:** Match Memory is a portable import/export feature. It does not automatically save data in the website folder or browser storage.

### 📁 Export Results
Export comparison results in:
- CSV
- TXT
- JSON

### 🕒 Session History
- View previous comparisons during the current session.
- Reopen previous comparison results.
- Compare historical results with the current comparison.
- Import and export session history.

### 🎨 User Interface
- Modern music-inspired interface.
- Dark and light themes.
- Responsive desktop and mobile layout.
- Progress indicators during playlist comparison.

---

## 📂 Project Structure

The project is organized into separate HTML, CSS, JavaScript, and configuration files.

```text
MusicComparator/
│
├── index.html
├── app.js
├── style.css
├── review.css
├── manifest.webmanifest
├── sw.js
│
├── README.md
└── LICENSE
```

### 📄 Purpose of Each File

| File | Purpose |
|---|---|
| `index.html` | Main entry point of the website. Contains the application layout, navigation sidebar, header, content section, file inputs, and references to the CSS and JavaScript files. |
| `app.js` | Main application logic. Handles playlist importing, parsing M3U/TXT/CSV files, song matching, comparison results, match memory, manual review, session history, settings, and exports. |
| `style.css` | Main stylesheet. Controls the overall appearance, colors, typography, sidebar, dashboard, tables, buttons, cards, modals, dark/light themes, and responsive layout. |
| `review.css` | Additional stylesheet specifically for the match review workspace. Controls review tabs, song lists, candidate selection panels, unmatched filters, and missing-song sections. |
| `manifest.webmanifest` | Web App Manifest. Provides configuration metadata used by browsers for the web app experience, such as its application identity and display-related settings. |
| `sw.js` | Service Worker. Handles caching of the website's static assets and supports loading the application when offline after the required resources have been cached. |
| `README.md` | Project documentation. Explains the application, features, installation, file structure, usage, and licensing. |
| `LICENSE` | Contains the MIT License terms governing the use, modification, and distribution of the project. |

### 🔗 How the Files Work Together

```text
                 index.html
                      |
          +-----------+-----------+
          |                       |
       style.css               app.js
          |                       |
      review.css          Playlist Processing
                                  |
                         Song Matching Engine
                                  |
                    +-------------+-------------+
                    |             |             |
                Match Memory  Session History  Exports

          manifest.webmanifest
                      |
               Web App Metadata

                      sw.js
                      |
             Static Asset Caching
```

---

## 🔒 Privacy

Soundcheck is designed with privacy in mind.

- All playlist processing happens locally in your browser.
- Playlist files are not uploaded to a server.
- No account or login is required.
- No backend database is required.
- No localStorage, sessionStorage, IndexedDB, or cookies are used for your playlist data.
- Match Memory and session history remain in memory until the page is refreshed or closed.

**Your music data stays on your device.**

---

## 🚀 How to Use

1. Open [Soundcheck](https://aswins404.github.io/MusicComparator).
2. Upload your local playlist in M3U or M3U8 format.
3. Upload your Spotify playlist export in TXT or CSV format.
4. Click **Compare Playlists**.
5. Explore the comparison results.
6. Review uncertain matches and confirm or reject them.
7. Export your results or Match Memory if you want to preserve your records.

---

## 🧠 How to Use Match Memory

Match Memory allows you to carry your previous matching decisions into future sessions.

1. Open the **Match Memory** section.
2. Click **Export Match Memory JSON**.
3. Save the downloaded JSON file.
4. In a future session, open Match Memory.
5. Click **Import Match Memory**.
6. Select your previously exported JSON file.

Match Memory is portable and independent of the website source files. You can keep your exported JSON file separately and import it whenever required.

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- JSON
- Web App Manifest
- Service Workers
- Progressive Web App technologies

No backend server or database is required.

---

## 💻 Run Locally

1. Clone the repository:

```bash
git clone https://github.com/aswins404/MusicComparator.git
```

2. Open the project folder:

```bash
cd MusicComparator
```

3. Start a local HTTP server:

```bash
python -m http.server 8000
```

4. Open your browser and visit:

```text
http://localhost:8000
```

---

## 🌐 GitHub Pages Deployment

Soundcheck is a static website and can be hosted using GitHub Pages.

1. Upload all project files to your GitHub repository.
2. Open repository **Settings**.
3. Navigate to **Pages**.
4. Select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder.
6. Save your settings.

Your website will be available through your GitHub Pages URL.

---

## 📄 License

This project is licensed under the **MIT License**.

The full license terms are available in the `LICENSE` file included in this repository.

You are free to use, modify, and distribute this software under the terms of the MIT License.

---

## 🎶 Enjoy Your Music Library!

Soundcheck makes comparing music libraries easier, helping you identify missing songs, organize matching tracks, and keep your playlists in sync.

🌐 **Live Website:** [Open Soundcheck](https://aswins404.github.io/MusicComparator)
