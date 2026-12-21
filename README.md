# ClassTrack: Smart Attendance

A Flutter attendance app for university classes. The teacher opens a session at their own location for two minutes, students punch in from their phones, and the server checks the GPS distance, the session time and the student's enrollment before it records anything. A quiz mode, a live dashboard and a per-student report come with it.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![Tests](https://img.shields.io/badge/tests-53-blue)

---

## Features

### Teacher side

- **Classes with their own ID.** The teacher picks a class name, semester and class ID (4 to 12 letters or numbers). The ID is written once to `class_codes`, so two teachers can never hold the same one, and students join with it.
- **Start a session.** Choose punch-in or quiz, set the allowed radius (10 to 300 m, with 25/50/100/200 presets), and the phone's current position becomes the centre of the circle. A session lasts exactly 2 minutes.
- **Quiz mode.** Write 5 questions with 4 options each, or let the AI draft them from a lecture title and edit the drafts before starting. Correct answers never reach the client.
- **Live dashboard.** Present, rejected, absent and waiting counters, a status filter, the top 3 quiz scores, copy the session as CSV, and close the session early.
- **Absence is automatic.** When a session expires, the backend marks every enrolled student without a record as absent.
- **Class report.** Present, rejected, absent and attendance percentage per student over finished sessions, sorted by percentage, copyable as CSV.
- **Dark and light theme**, English and Arabic interface.

### Student side

- **Join with a class ID** shared by the teacher.
- **Active sessions appear live**, with the allowed radius and the distance to the teacher shown before the button is pressed.
- **Punch in.** The app collects a fresh, stable GPS fix (up to 45 seconds of samples) and sends it to the backend, which makes the real decision.
- **Clear result.** Accepted in green, or the reason: outside the area, expired, already recorded, not enrolled, fake location, weak GPS. A rejected punch shakes the button.
- **Quiz with a countdown ring.** Submit stays disabled until all 5 questions are answered.
- **History** with the number of sessions attended and a streak of consecutive sessions.
- **Profile:** edit name and student ID, reset the password by email, switch theme and language, sign out.

Sign-in is email and password or Google. The role is chosen once, on the first sign-in, and stored in `users`.

## How the attendance rule works

1. The teacher starts a session. The worker stores the class, the centre (latitude, longitude), the radius, the start time and `expiryTime = start + 120 s`.
2. The student taps PUNCH IN. The app asks the device for a location fix and drops stale or weak readings: a fix older than 15 seconds, or an accuracy worse than 150 m on a phone (the web build and the worker allow up to 2000 m, because a browser has no GPS and positions come from Wi-Fi and IP).
3. The worker re-checks everything inside a Firestore transaction, in this order: session active and not expired, student enrolled, GPS present and valid, accuracy acceptable, fix fresh, quiz answers graded against `session_keys`, location not mocked, distance within the radius.
4. The record ID is `sessionID_studentID`, so one student can hold at most one record per session. A student already marked present gets `already_recorded` instead of a second write.
5. Everything the app shows before the call is a preview. The decision comes back from the server.

## Architecture

MVVM with a repository layer:

```
View (screens, widgets)
   |  reads state, sends intents
   v
ViewModel (ChangeNotifier)  ----->  Repository interface  ----->  Firebase Auth / Firestore
   ^                                        |                       Cloudflare Worker
   |  notifyListeners()                     |                       Geolocator
   +------- ListenableBuilder / StreamBuilder
                                            |
                              fakes in /test replace the repositories
```

| Layer | Folder | Rule |
|---|---|---|
| View | `lib/screens`, `lib/widgets` | No Firestore, no location code |
| ViewModel | `lib/viewmodels` | Repositories arrive through the constructor |
| Contracts | `lib/repositories/interfaces.dart` | Auth, Class, Session, Attendance, Location, AI |
| Implementation | `lib/repositories/firebase_repositories.dart` | The only file that imports Firebase and Geolocator |
| Pure logic | `lib/core` | Radius, expiry, decision order, quiz score, reports |
| Models | `lib/models/models.dart` | Plain Dart classes, no Firebase types |

The view models are `AuthViewModel`, `TeacherHomeViewModel`, `ClassViewModel`, `StartSessionViewModel`, `DashboardViewModel`, `ReportViewModel`, `StudentHomeViewModel`, `PunchInViewModel`, `QuizViewModel`, `HistoryViewModel` and `ProfileViewModel`. They extend `BaseViewModel`, which guards `notifyListeners()` after dispose. Because the repositories are interfaces, the whole test suite runs without a Firebase project.

## Backend

- **`tracker-worker/`**: Cloudflare Worker in TypeScript with four endpoints, `startSession`, `submitAttendance`, `closeSession` and `generateQuiz`. It verifies the Firebase ID token, talks to Firestore through the REST API, and keeps the Gemini key and the service account in Worker secrets.
- **`functions/`**: the same four endpoints as Firebase Cloud Functions. Kept as the reference version of the same rules; the app sends its calls to the Worker.
- **`firestore.rules`**: clients cannot write `attendance_sessions`, `session_keys` or `attendance_records`, so a modified app cannot invent a session or a present record. Students read only their own records and sessions of classes they are enrolled in; teachers read only their own classes. Profile updates keep `role` and `email` immutable.

## Project structure

```
.
├── lib/
│   ├── core/                  attendance_rules.dart, validators.dart (pure, unit tested)
│   ├── models/                plain data classes
│   ├── repositories/          interfaces.dart + firebase_repositories.dart
│   ├── viewmodels/            one ChangeNotifier per screen
│   ├── screens/               auth, profile, teacher/*, student/*
│   ├── widgets/               shared UI kit, countdown ring, shake, cards
│   ├── app_settings.dart      theme, language and the English/Arabic strings
│   └── main.dart              app entry, dependency wiring, auth gate
├── test/                      attendance_rules_test, view_models_test, screens_test, fakes
├── tracker-worker/            Cloudflare Worker backend (TypeScript)
├── functions/                 the same endpoints as Cloud Functions
├── firestore.rules            server-side access rules
├── firebase.json              Firestore rules and Functions config
├── screenshots/               images used in this README
└── docs/PROJECT_NOTES.md      technical notes on the code
```

## Getting started

**Requirements:** Flutter 3 with Dart 3, a Firebase project with Authentication and Firestore enabled, Node 20+ and a Cloudflare account for the worker.

1. Install the packages:

   ```bash
   flutter pub get
   ```

2. Connect Firebase. Create the project, enable Email/Password and Google sign-in, add an Android app, then either run `flutterfire configure` or place `google-services.json` in `android/app/` and keep `lib/firebase_options.dart` in sync with the project.

3. Deploy the Firestore rules:

   ```bash
   firebase deploy --only firestore:rules
   ```

4. Deploy the worker:

   ```bash
   cd tracker-worker
   npm install
   npx wrangler secret put FIREBASE_SERVICE_ACCOUNT_JSON
   npx wrangler secret put GEMINI_API_KEY
   npx wrangler deploy
   ```

   `FIREBASE_PROJECT_ID` is set in `wrangler.jsonc`. Keep `ALLOWED_ORIGINS` to the origins that are allowed to call the worker.

5. Run the app with the worker URL:

   ```bash
   flutter run --dart-define=WORKER_BASE_URL=https://<your-worker>.workers.dev
   ```

   Without `WORKER_BASE_URL` the app still signs in and reads Firestore, but starting a session or punching in returns "Backend URL is not configured".

## Tests

```bash
flutter test
flutter test --coverage   # writes coverage/lcov.info
```

53 tests: 45 unit tests (28 for the attendance rules, expiry, decision order, scoring and reports; 17 for the view models against handwritten fake repositories) and 8 widget tests that drive the real screens, including the rejected punch-in, the distance line, the quiz submit guard, the login validation and the profile screen. Line coverage of `lib/` is 76.5%.

## Screenshots

| | |
|---|---|
| <img src="screenshots/teacher-home.png" width="300" alt="Teacher home"> | <img src="screenshots/start-session.png" width="300" alt="New session"> |
| **Teacher home.** Class, student and session totals, then the class list. | **New session.** Allowed radius, the 2-minute window and the AI quiz draft. |
| <img src="screenshots/live-dashboard.png" width="300" alt="Live dashboard"> | <img src="screenshots/student-punch-in.png" width="300" alt="Student punch-in"> |
| **Live dashboard.** Countdown with present, rejected, absent and waiting, live. | **Student side.** Distance to the teacher and GPS accuracy before punching in. |
| <img src="screenshots/quiz.png" width="300" alt="AI quiz draft"> | <img src="screenshots/class-report.png" width="300" alt="Class report"> |
| **Quiz draft.** Five AI questions the teacher reviews and edits. | **Class report.** Present, rejected, absent and percentage per student. |
