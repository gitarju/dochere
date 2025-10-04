# DocHere - Doctor Appointment Booking App

DocHere is a Flutter-based mobile application designed to streamline the process of booking doctor appointments. This app provides a user-friendly interface for patients to find doctors, view their schedules, and book appointments with ease.

## Features

- **User Authentication:** Secure sign-up and login functionality.
- **Doctor Search:** Easily search for doctors by specialty, name, or location.
- **View Doctor Profiles:** Access detailed profiles of doctors, including their qualifications, experience, and patient reviews.
- **Appointment Scheduling:** A simple and intuitive calendar to view available slots and book appointments.
- **Appointment Management:** View and manage your upcoming and past appointments.
- **Notifications:** Get reminders for your upcoming appointments.

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- Flutter SDK: Make sure you have the Flutter SDK installed. For more information, see the [Flutter documentation](https://flutter.dev/docs/get-started/install).
- A code editor like VS Code or Android Studio.

### Installation

1. **Clone the repo**
   ```sh
   git clone https://github.com/your_username/dochere.git
   ```
2. **Navigate to the project directory**
   ```sh
   cd dochere
   ```
3. **Install dependencies**
   ```sh
   flutter pub get
   ```
4. **Run the app**
   ```sh
   flutter run
   ```

## Folder Structure

The project follows a standard Flutter project structure, with the core application logic located in the `lib` directory.

```
dochere/
├── android/          # Android specific files
├── ios/              # iOS specific files
├── lib/              # Main source code
│   ├── pages/        # UI Pages
│   │   ├── sub_pages/
│   │   ├── doctor_page.dart
│   │   ├── home_page.dart
│   │   ├── profile_page.dart
│   │   └── schedule_page.dart
│   ├── home.dart     # Main screen with bottom navigation
│   ├── main.dart     # Entry point of the application
│   └── theme.dart    # App theme and styling
├── test/             # Test files
├── assets/           # Images, fonts, etc.
├── pubspec.yaml      # Project dependencies and configuration
└── README.md         # This file
```

## Dependencies

This project uses several open-source packages:

- [shared_preferences](https://pub.dev/packages/shared_preferences): For storing simple data on the device.
- [salomon_bottom_bar](https://pub.dev/packages/salomon_bottom_bar): A beautiful bottom navigation bar.
- [material_design_icons_flutter](https://pub.dev/packages/material_design_icons_flutter): A comprehensive set of Material Design icons.
- [google_fonts](https://pub.dev/packages/google_fonts): For using a wide variety of fonts from Google Fonts.
- [cupertino_icons](https://pub.dev/packages/cupertino_icons): iOS-style icons.

For a full list of dependencies, see the `pubspec.yaml` file.