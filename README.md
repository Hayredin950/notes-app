# CRUD Notes App — Flutter

A fully functional Flutter note-taking application that performs **CRUD** (Create, Read, Update, Delete) operations against the [JSONPlaceholder](https://jsonplaceholder.typicode.com) public REST API (`/posts` endpoint as notes storage).
  
---

## Assignment Requirements Coverage
 
| Requirement | Assignment 1 (dio + Bloc) | Assignment 2 (http + Provider) | This Project |
|---|---|---|---|
| CRUD Operations | ✅ | ✅ | ✅ Full Create / Read / Update / Delete |
| Public API | JSONPlaceholder | JSONPlaceholder | `https://jsonplaceholder.typicode.com/posts` |
| State Management | Bloc | **Provider / ChangeNotifier** | ✅ `provider: ^6.1.2` + `NotesProvider` |
| HTTP Networking | dio | **http** | ✅ `http: ^1.2.1` |
| Clean Project Structure | ✅ | ✅ | ✅ Feature-layered `lib/` folders |
| Error Handling | ✅ | ✅ | ✅ Per-operation error states with retry |
| Loading States | ✅ | ✅ | ✅ Per-operation `CircularProgressIndicator` |

---

## Project Structure

```
crud_notes_app/
├── lib/
│   ├── main.dart                    # App entry point, ChangeNotifierProvider setup
│   ├── models/
│   │   └── post.dart                # Note data model (fromJson / toJson / copyWith)
│   ├── services/
│   │   └── api_service.dart         # All HTTP calls via the http package
│   ├── providers/
│   │   └── posts_provider.dart      # NotesProvider — global state for all CRUD ops
│   ├── screens/
│   │   ├── home_screen.dart         # List all notes (READ) + search + pull-to-refresh
│   │   ├── create_post_screen.dart  # Create new note (CREATE) with form validation
│   │   ├── post_detail_screen.dart  # View full note (READ) + Edit + Delete buttons
│   │   └── edit_post_screen.dart    # Edit existing note (UPDATE) with pre-filled form
│   └── widgets/
│       ├── post_card.dart           # Reusable NoteCard with Edit/Delete actions
│       ├── loading_widget.dart      # Centered CircularProgressIndicator
│       └── error_widget.dart        # Error view with Retry button
├── pubspec.yaml                     # Dependencies: flutter, provider, http
├── analysis_options.yaml
└── README.md
```

---

## Architecture

### State Management — `NotesProvider` (Provider pattern)

```
Widget calls provider method (e.g. createNote)
            │
            ▼
  NotesProvider sets status = loading → notifyListeners()
            │
            ▼
  ApiService executes HTTP request
            │
        ┌───┴───┐
      success  error
        │         │
        ▼         ▼
  update _notes  set _errorMessage
  status=success  status=error
        │         │
        └───┬───┘
            ▼
      notifyListeners()
            │
            ▼
  Consumer<NotesProvider> rebuilds UI
```

### HTTP Layer — `ApiService`

All network calls use the `http` package and return typed Dart objects:

```dart
// GET  /posts       → List<Note>
await _api.fetchNotes();

// GET  /posts/:id   → Note
await _api.fetchNote(id);

// POST /posts       → Note (201 Created)
await _api.createNote(title: title, body: body);

// PUT  /posts/:id   → Note (200 OK)
await _api.updateNote(note);

// DELETE /posts/:id → void (200 OK)
await _api.deleteNote(id);
```

---

## Screenshots

### Home Screen — Read All Notes

![Home Screen](screenshots/home_list.png)

Fetches all notes from `GET /posts` on launch. Shows title, excerpt, word count, tags, and pin / Edit / Delete quick-action buttons per card. Live search filters across title and body. Pull-to-refresh triggers a new `GET /posts`.

---

### Create Note — Create Operation

![Create Screen](screenshots/create_screen.png)

Form with title and content fields, rich-text toolbar (bold, italic, underline, strikethrough, lists, code), and a Tags input. Submits via `POST /posts`. On success, the new note is prepended to the list.

---

### Note Detail — Read Single Note

![Detail Screen](screenshots/detail_screen.png)

Displays the full note title and body with metadata (word count, date). Header contains Bookmark, Edit (pencil), and Delete (trash) icon buttons.

---

### Read Detail — Full Content View

![Read Detail](screenshots/read_detail.png)

Renders the full markdown body including bold, italic, strikethrough, block quotes, inline code, and image attachments. Shows all formatting applied during the Create / Edit flow.

---

### Edit Note — Update Operation

![Edit Screen](screenshots/edit_screen.png)

Pre-populated form with the note's current title and body, rich-text toolbar, attachment picker, and tags. On save, sends `PUT /posts/:id`. Changes are reflected immediately in the list and detail screen via Provider state.

---

### Delete Note — Delete Operation

![Delete Screen](screenshots/delete_screen.png)

A confirmation dialog appears before any deletion showing the note title and a warning that it cannot be recovered. On confirm, sends `DELETE /posts/:id`. The note is removed from the list and the user is navigated back to the Home screen.

---

### Pinned / Bookmarked Notes

![Pinned Screen](screenshots/pinned_screen.png)

Tap the bookmark icon on any note card to pin it. Pinned notes appear on the **Pinned** tab with their full card (image attachments, tags, word count, and quick actions) for fast access without scrolling through the full list.

---

## How to Run

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install) ≥ 3.3.0
- Dart ≥ 3.3.0
- An Android emulator, iOS simulator, or physical device

### Steps

```bash
# 1. Create a new Flutter project and copy these files into it
flutter create crud_notes_app
cd crud_notes_app

# Copy the lib/ folder and pubspec.yaml from this repo into crud_notes_app/

# 2. Install dependencies
flutter pub get

# 3. Run the app
flutter run

# Run on a specific device
flutter run -d chrome          # Web
flutter run -d <device-id>     # Mobile
```

### No API keys needed

The app calls the public JSONPlaceholder API — no configuration required.

---

## Key Packages

| Package | Version | Purpose |
|---|---|---|
| `provider` | ^6.1.2 | State management (NotesProvider / Consumer) |
| `http` | ^1.2.1 | HTTP networking (GET, POST, PUT, DELETE) |
| `flutter` | SDK | UI framework |

---

## Clean Architecture Principles Applied

| Principle | Implementation |
|---|---|
| **Separation of concerns** | Models, Services, Providers, Screens, Widgets each in their own folder |
| **Single responsibility** | `ApiService` only handles HTTP; `NotesProvider` only manages state |
| **Dependency injection** | `NotesProvider` creates `ApiService` internally; can be swapped for testing |
| **Error isolation** | Every async method catches exceptions and surfaces them via `errorMessage` |
| **Immutability** | `Note` uses `copyWith` instead of mutable fields |

---

*CRUD Note-taking app using the `http` package and `Provider` state management — Betsegaw Lemma assignment submission.*
# flutter-crud-notes-app
