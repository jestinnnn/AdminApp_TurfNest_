# turfnest_admin



A new Flutter project.

## Getting Started




### Screenshots

![Screenshot_20240522_111119.jpg](https://github.com/AswinAzikar/TurfNest_Admin/assets/65263396/2688c1c4-d77d-4782-bab9-1b8fdd153842)

![Screenshot_20240522_111115.jpg](https://github.com/AswinAzikar/TurfNest_Admin/assets/65263396/3d54db36-7001-4f6a-b30d-2c87846dd569)

# TurfNest Admin — Turf Management Application

A Flutter-based administrative application designed to
simplify turf booking management, slot monitoring and
facility administration.

## Project Overview

TurfNest Admin is the administrative companion application
for the TurfNest online turf booking platform.

It provides turf vendors with a centralized dashboard to
monitor reservations, manage available slots, track booking
tickets and oversee daily turf operations.

## Key Features

### Admin Dashboard

- Daily booking overview
- Available slot monitoring
- Booked ticket listing
- Customer booking details
- Active and expired ticket indicators
- QR-based ticket interface

### Turf Management

- Turf controls
- Sports management
- Booking history
- Customer feedback management
- Administrator profile

## System Architecture

```mermaid
flowchart TD
    A[TurfNest User App] --> B[Backend Database]
    B --> C[TurfNest Admin App]
    C --> D[Admin Dashboard]
    C --> E[Turf Controls]
    C --> F[Sports Management]
    C --> G[Feedback]
    C --> H[Turf History]
    D --> I[Booking Monitoring]
    D --> J[Slot Availability]
    D --> K[Ticket Status]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Application programming language |
| Firebase | Backend integration |
| Firebase Authentication | Account management |
| Material Design | User interface design |

## Application Screenshots

| Admin Dashboard | Management Menu |
|:---:|:---:|
| ![Dashboard](screenshots/dashboard.jpg) | ![Menu](screenshots/menu.jpg) |

## Application Modules

| Module | Description |
|---|---|
| Dashboard | Daily booking and availability overview |
| Booked Tickets | Customer booking information and ticket status |
| Turf Controls | Turf facility management |
| Sports | Sports management interface |
| Feedback | Customer feedback interface |
| Turf History | Historical booking information |
| Profile | Administrator account interface |

## Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Android SDK
- Firebase project configuration

### Installation

Clone the repository and navigate to the project directory.

Install the required dependencies:

```bash
flutter pub get
```

Configure the Firebase backend using the required project
configuration files.

Run the application:

```bash
flutter run
```

### Build Android APK

```bash
flutter build apk --release
```

## Future Enhancements

- Revenue analytics
- Advanced booking reports
- QR-based ticket verification
- Custom slot pricing
- Automated booking notifications
- Multiple turf facility management
- Enhanced administrative access control

## Development Status

Currently open for further development and improvements.

## Author

Jestin Joy

Developed as part of the TurfNest turf booking ecosystem.
