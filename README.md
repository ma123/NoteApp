# Note App

A simple, offline note-taking app for Android, built with Jetpack Compose, Room, and clean architecture. Notes stay on the device; there is no account and no network access.

## Features

- **Create and edit notes** with a title and content.
- **Five background colours** per note (red-orange, light green, violet, baby blue, red-pink), with an animated colour change while editing.
- **Sort** by title, date, or colour, ascending or descending, from a collapsible order section.
- **Delete with undo**: deleting shows a snackbar with an **Undo** action that restores the note.
- **Validation**: a note cannot be saved with an empty title or empty content.
- Fully offline: everything is stored in a local Room database.

## Tech stack

| Area | Library |
| --- | --- |
| UI | Jetpack Compose, Material 3, Navigation Compose, Compose animations |
| Architecture | MVVM, clean architecture with use cases |
| Dependency injection | Hilt |
| Local storage | Room |
| Async | Kotlin coroutines and Flow |

## Architecture

The domain layer exposes one use case per action, grouped in `NoteUseCases`:

| Use case | What it does |
| --- | --- |
| `GetNotes` | Streams all notes, sorted by the selected `NoteOrder` |
| `GetNote` | Loads one note by id for editing |
| `AddNote` | Validates and inserts or updates a note |
| `DeleteNote` | Removes a note |

```text
app/src/main/java/com/example/noteapp/
├── data/
│   ├── data_source/   Room database and NoteDao
│   └── repository/    NoteRepositoryImpl
├── di/                Hilt AppModule
├── domain/
│   ├── model/         Note entity and InvalidNoteException
│   ├── repository/    NoteRepository interface
│   ├── use_case/      AddNote, DeleteNote, GetNote, GetNotes
│   └── util/          NoteOrder and OrderType
└── presentation/
    ├── notes/         List screen, sorting, delete with undo
    └── add_edit_note/ Editor with colour picker
```

## Getting started

### Requirements

- Android Studio (Hedgehog or newer recommended)
- JDK 17
- An Android device or emulator with Android 8.0 (API 26) or newer

No API keys or external services are needed.

### Build and run

Open the project in Android Studio and press **Run**. Android Studio downloads the right Gradle version on the first sync.

From the command line, note that the Gradle wrapper files (`gradle/wrapper/`) are not in the repository. Generate them once with a locally installed Gradle 8.0 or newer, then build:

```bash
gradle wrapper --gradle-version 8.0
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

The project uses Android Gradle Plugin 8.1.1, which needs Gradle 8.0 or newer.

## Notes

- Dependencies date from 2023 (Compose BOM 2023.03, compile SDK 33, Room 2.4). Android Studio may suggest upgrades; the project builds as is with JDK 17.
- Some networking libraries (Retrofit, OkHttp, Coil) are declared in `build.gradle.kts` but are not used by the app.

This is a learning project that demonstrates clean architecture with use cases, Room, and state handling in Compose.
