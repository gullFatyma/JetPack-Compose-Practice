# Mobile-App-Development (gullapplication)

A Jetpack Compose practice repo. Each `.kt` file is a standalone demo of one Compose component or concept — this is not an app with a real user flow. `MainActivity.kt` is just the switchboard: it wires the theme and calls whichever demo is currently uncommented in `setContent {}`.

## Structure

Files live under `com.example.gullapplication`. To view a specific demo, uncomment its call in `MainActivity.kt` and comment out the rest — only one top-level composable runs at a time.

## Components covered

| File | Concept |
|---|---|
| `AlertDialogueBox.kt` | Alert dialogs |
| `AnimatedBox.kt` | Basic animation APIs |
| `Badges.kt` | Badge component |
| `BottomNavigationBar.kt` | Bottom navigation |
| `BottomSHeet.kt` | Modal / persistent bottom sheets |
| `Button.kt` | Button variants |
| `CheckBox.kt` | Checkbox state handling |
| `ColumnANDRowTypes.kt` | `Column` / `Row` layout basics |
| `DatePicker.kt` | Date picker dialog |
| `ElevatedCard.kt` | Card elevation/surface styles |
| `FloatingButton.kt` | FAB variants |
| `HomeScreen.kt` | Composing a screen from smaller components |
| `Images.kt` | Image loading/display |
| `InputChips.kt` | Chip input components |
| `layouts.kt` | ConstraintLayout, Box, layout modifiers |
| `Menus.kt` | Dropdown/context menus |
| `Navigation.kt` | Navigation basics |
| `NavigationDrawer.kt` | Drawer navigation |
| `OutlinedText.kt` | Outlined text fields |
| `practice.kt` | General scratch/practice space |
| `ProgressIndicator.kt` | Linear/circular progress indicators |
| `TextAndTypoGraphy.kt` | Text styling and typography |

### Additional demos referenced in `MainActivity.kt`

These are commented-out calls in the switchboard — confirm which file each actually lives in before relying on this list:

- `AccessString()`, `PartialSelectableText()`, `AnnotatedStringWithListenerSimple()` — text/annotated string handling
- `PartialBottomSheet()`, `MyScreen()` — additional bottom sheet / screen composition examples
- `dropDownMenuExample()` — dropdown menus
- `CircleProgressExample()`, `ProgressExample()` — progress indicator variants
- `NavigationDrawerExample()` — drawer navigation
- `PullToRefreshExample()` — pull-to-refresh
- `SearchBarExample()` — search bar
- `SegmentedButtonExample()` — segmented buttons
- `SliderExample()` — slider input
- `SnackbarExample()` — snackbars
- `DatePickerExample()`, `TimePickerExample()` — date/time pickers
- `AppExample()` — currently active demo

## Requirements

- Android Studio, Kotlin, Jetpack Compose BOM
- `androidx.constraintlayout:constraintlayout-compose` for `layouts.kt` — the classic View-based `constraintlayout` artifact won't resolve `ConstraintLayout`/`createRefs()` from the Compose package.

## How to run

Open in Android Studio, pick a device, uncomment the demo you want inside `MainActivity.kt`'s `setContent {}`, run.

## Status

Work in progress — components get added as they're learned. Table above needs a periodic audit against the actual file tree; commented-out lines in `MainActivity.kt` drift out of sync with reality fast.
