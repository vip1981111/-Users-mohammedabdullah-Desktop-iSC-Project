# CLAUDE.md — iSC-Project

## Project Overview

This repository is part of a portfolio of iOS mobile applications developed by vip1981111. The project is in its initial stage — the repository has been created but does not yet contain application code.

**Owner:** vip1981111
**Platform:** iOS (expected)
**Repository:** `-Users-mohammedabdullah-Desktop-iSC-Project`

This project is part of a portfolio of 13+ iOS apps (see the [December 30 Plan](https://github.com/vip1981111/unit-master/blob/main/خطة-30-ديسمبر.md) and [apps-status-april-2026.md](apps-status-april-2026.md) for the full roadmap). The apps in the portfolio include:

1. Quick Notes Pro+ (published)
2. Quotezia (published)
3. AllMeasure (ready for submission)
4. Hydro Reminder v1.0.1 (ready for submission)
5. MySubs++ — subscription tracker (ready for submission)
6. Masroofy — expense tracker (98% ready)
7. QR Pro Scanner (rejected — needs IAP metadata fix & rebuild)
8. Eltizami — habit tracker (uploaded to App Store Connect)
9. Taqwimi++ — calendar app (built and tested)
10. MushafBlue — Quran app (70% complete)
11. Tarkiz — focus/productivity app (in development)
12. AdMaker Pro (waiting for review)
13. TasksCall — task manager (Swift, in development)

**Firebase Status (April 2026 audit):** No apps currently use Firebase. All apps use direct AdMob integration and local storage (Hive, SQLite, SharedPreferences).

## Repository Status

**Current state: Empty repository — no source code committed yet.**

Once code is added, this document should be updated to reflect the actual architecture, dependencies, and conventions.

---

## Development Conventions (for AI Assistants)

### General Rules

- **Language:** Swift (expected, based on the iOS app portfolio)
- **Minimum iOS target:** iOS 16+ (follow existing portfolio conventions)
- **UI Framework:** SwiftUI preferred; UIKit where necessary
- **Architecture:** MVVM (Model-View-ViewModel) — consistent with modern iOS best practices
- **Localization:** Support Arabic (RTL) and English at minimum
- **Monetization:** AdMob ads + In-App Purchases (monthly: 9.99 SAR, yearly: 59.99 SAR, lifetime: 149.99 SAR — per portfolio standard)

### Code Style

- Use Swift naming conventions (camelCase for variables/functions, PascalCase for types)
- Keep view files focused — extract reusable components into separate files
- Use `@Observable` (iOS 17+) or `ObservableObject` for view models
- Prefer `async/await` over completion handlers
- Mark classes as `final` unless designed for inheritance
- Use `private` access control by default; widen only when necessary

### File Organization (Expected Structure)

```
iSC-Project/
├── App/                    # App entry point, App delegate
├── Models/                 # Data models
├── Views/                  # SwiftUI views
│   ├── Components/         # Reusable view components
│   └── Screens/            # Full-screen views
├── ViewModels/             # View models (MVVM)
├── Services/               # Networking, persistence, analytics
├── Utilities/              # Extensions, helpers
├── Resources/              # Assets, localization strings
│   ├── Assets.xcassets/
│   └── Localizable.xcstrings
├── Tests/                  # Unit tests
└── UITests/                # UI tests
```

### Dependencies & Tools

Based on the portfolio pattern, expected dependencies include:

- **Google Mobile Ads SDK** — for AdMob integration
- **StoreKit 2** — for in-app purchases
- **SwiftData** or **Core Data** — for local persistence
- **Swift Package Manager (SPM)** — preferred dependency manager

### Build & Run

```bash
# Open in Xcode
open *.xcodeproj
# or
open *.xcworkspace

# Build from command line
xcodebuild -scheme iSC-Project -destination 'platform=iOS Simulator,name=iPhone 15' build

# Run tests
xcodebuild test -scheme iSC-Project -destination 'platform=iOS Simulator,name=iPhone 15'
```

### Git Workflow

- **Main branch:** `main` — production-ready code
- **Feature branches:** `feature/<description>` or `claude/<session-id>`
- Write clear commit messages in English
- Do not commit secrets, API keys, or `.env` files
- Add `GoogleService-Info.plist` and other credential files to `.gitignore`

### Key Patterns to Follow

1. **Error handling:** Use Swift's `Result` type or `throws` — never silently ignore errors
2. **Accessibility:** Add accessibility labels and traits to all interactive elements
3. **Dark mode:** Support both light and dark appearances
4. **RTL support:** Test with Arabic locale to ensure proper right-to-left layout
5. **Data persistence:** Use SwiftData for new projects; Core Data if compatibility with older iOS is needed
6. **Networking:** Use `URLSession` with `async/await`; avoid third-party networking libraries unless required

### App Store Submission Checklist

Based on lessons learned from the portfolio (e.g., QR Pro Scanner rejection):

- [ ] All IAP products have complete metadata (title, description, screenshot)
- [ ] Privacy policy URL is set
- [ ] App icons for all required sizes
- [ ] Screenshots for all required device sizes
- [ ] App Review information is complete
- [ ] No placeholder content in the app
- [ ] Test IAP in Sandbox environment before submission

---

## Notes for AI Assistants

- This repository is part of a multi-app portfolio. Consistency with other apps in the portfolio matters.
- The owner communicates in Arabic. Code and commit messages should be in English, but user-facing strings should support Arabic.
- When this project gains code, update this CLAUDE.md with actual file paths, build commands, and architecture details.
- Prioritize simplicity and shipping speed — these are indie apps, not enterprise software.
- Always check the December 30 Plan for context on project goals and priorities.
