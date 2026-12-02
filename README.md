# UniMatch showcase

UniMatch is an Android capstone by Rhythm Bansal. It helps international students
explore a curated university catalog using country, degree, field and annual budget.
Rankings and explanations use deterministic preference-fit rules.

This public repository contains the project website, original app screenshots,
final showcase poster and installable Android debug demo. The application source
repository is private: <https://github.com/BansalRhythm/UniMatch>.

## Try the project

Open the live GitHub Pages link in this repository's About section. The website
includes the Android APK download, final poster PDF, stack details, scoring method,
engineering checks, known limitations and source links.

- Kotlin 2.0.21, Jetpack Compose / Material 3, and local SQLite.
- Android 8.0+ / API 26; compile and target SDK 35.
- 30 universities, 38 explicit offerings, and 29 cost estimates covering 23 universities.
- Scores express preference fit, not admission probability.
- No accounts, cloud synchronization or AI integration are implemented.

`downloads/build-info.json` records APK/poster SHA-256 hashes and build provenance.
The APK was built from a local working-tree snapshot; the pending catalog update
is identified there. This site repository is not the application's source history.

## Local preview

Run `python -m http.server 8765 --bind 127.0.0.1` in this directory, then open
<http://127.0.0.1:8765/>. The site needs no dependency installation or build step.
