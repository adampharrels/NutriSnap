# NutriSnap

NutriSnap is an Android food recognition and nutrition diary app. It lets users take or choose a food photo, runs an on-device TensorFlow image classifier, shows likely food matches with nutrition details, and saves selected foods into a local diary for calorie progress tracking.

![NutriSnap logo](screenshots/logo.png)

## Features

- Capture a food photo with the device camera or choose one from the gallery.
- Classify food images on device using a bundled TensorFlow model.
- Display nutrition details including serving size, calories, protein, fat, and carbohydrates.
- Add recognized foods to a diary with a serving amount.
- Browse diary entries by date.
- View recent calorie totals in a progress chart.
- Store food metadata and diary entries locally with SQLite.

## Screenshots

| Home | Results | Add food |
| --- | --- | --- |
| ![Home screen](screenshots/main.png) | ![Results screen](screenshots/results.png) | ![Add food dialog](screenshots/add_food.png) |

| Diary | Progress |
| --- | --- |
| ![Diary screen](screenshots/diary.png) | ![Diary progress screen](screenshots/diary_2.png) |

## Tech Stack

- Java
- Android SDK 25, minimum SDK 21
- Gradle 4.4 with Android Gradle Plugin 3.1.1
- Android Support libraries
- TensorFlow Android `1.2.0-preview`
- MPAndroidChart `v3.0.2`
- SQLite

## Project Structure

```text
.
+-- app/src/main/java/com/example/huyng/nutrisnap
|   +-- MainActivity.java              # Camera/gallery entry point
|   +-- ResultActivity.java            # Image classification and result display
|   +-- DiaryActivity.java             # Diary/progress container
|   +-- DiaryFragment.java             # Date-based diary list
|   +-- ProgressFragment.java          # Calorie chart
|   +-- classifier/                    # TensorFlow classifier wrapper
|   +-- database/                      # SQLite models and repositories
+-- app/src/main/assets
|   +-- rounded_graph.pb               # TensorFlow model
|   +-- retrained_labels.txt           # Class labels
|   +-- food_data.json                 # Nutrition data
+-- screenshots/                       # README screenshots
```

## Getting Started

### Prerequisites

- Android Studio
- JDK 8
- Android SDK Platform 25
- Android SDK Build Tools 27.0.3
- An Android device or emulator running Android 5.0/API 21 or newer

This project uses older Android tooling and `jcenter()` dependencies. If Gradle sync fails in a modern Android Studio install, make sure the required SDK/build tools are installed and that legacy dependency resolution is still available.

### Build

Clone the repository, then build with the included Gradle wrapper:

```sh
./gradlew assembleDebug
```

On Windows:

```bat
gradlew.bat assembleDebug
```

The debug APK will be generated under:

```text
app/build/outputs/apk/debug/
```

### Run

Open the project in Android Studio, let Gradle sync, then run the `app` configuration on a device or emulator.

The app declares camera access as required, so a physical Android device is recommended for testing photo capture. Gallery image selection can also be used for classification.

## Tests

Run local unit tests:

```sh
./gradlew test
```

Run instrumentation tests on a connected device or emulator:

```sh
./gradlew connectedAndroidTest
```

## Model and Data

NutriSnap ships with its model and lookup data in `app/src/main/assets`:

- `rounded_graph.pb` is loaded by `TensorFlowImageClassifier`.
- `retrained_labels.txt` contains the classifier labels.
- `food_data.json` maps labels to nutrition information and seeds the local SQLite database.

If you replace the model, keep the labels and JSON keys aligned with the class names returned by the classifier.

## Notes

- Package name: `com.example.huyng.nutrisnap`
- The app stores diary data locally in `nutrisnap.db`.
- Captured images are temporarily written through the app's `FileProvider`.
- Saved diary images are stored in app-private internal storage.
