# Campus Bus Route Optimization using GNSS and GIS

A Flutter web application for tracking and optimizing campus bus routes using Global Navigation Satellite System (GNSS) and Geographic Information System (GIS) technologies.

## Features

- **Home Screen**: View active buses with real-time status and last updated information
- **Map Screen**: Interactive Google Maps with bus markers and location details
- **Profile Screen**: Comprehensive project information including description, scope, objectives, methodology, and tools

## Project Structure

```
lib/
  main.dart
  screens/
    home_screen.dart
    map_screen.dart
    profile_screen.dart
  widgets/
    bus_card.dart
```

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK

### Installation

1. Install dependencies:
```bash
flutter pub get
```

2. Run the application:
```bash
flutter run -d chrome
```

## Dependencies

- `google_maps_flutter`: For map visualization and location services
- `cupertino_icons`: Material design icons

## Map Setup

This application uses **OpenStreetMap** via `flutter_map` - **NO API KEY REQUIRED!**

The map works out of the box with no additional setup needed. OpenStreetMap is free and open-source.

### Run the app:
```bash
flutter pub get
flutter run -d chrome
```

## Deployment to GitHub Pages

This app is configured for automatic deployment to GitHub Pages!

### Quick Deploy:

1. **Push your code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository → **Settings** → **Pages**
   - Under **Source**, select **GitHub Actions**
   - The workflow will automatically build and deploy your app

3. **Access your site:**
   - Your app will be live at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

For detailed instructions, see [DEPLOYMENT.md](DEPLOYMENT.md)

## Notes

- The map screen uses placeholder coordinates (28.7041, 77.1025) - replace with your actual campus coordinates
- OpenStreetMap is completely free and doesn't require any API keys or billing setup
- The map uses OpenStreetMap tiles which are free for all use cases
- GitHub Pages deployment is automatic on every push to `main` branch

