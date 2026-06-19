# 🐾 Paw Finder

Paw Finder is a modern, feature-rich Android mobile application designed to bridge the gap between lost pets and their families, facilitate pet adoptions, and build a supportive community for pet owners and animal lovers.

---

## 🚀 Features

### 📍 Lost & Found Pet Tracker
* **Real-time Reporting:** Report a lost or spotted pet instantly with details like last seen location, photos, description, and contact info.
* **Interactive Map Integration:** View geo-tagged reports on a Google Maps interface to trace recent sightings in your vicinity.
* **Instant Alerts:** Send push notifications to users near the area where a pet went missing.

### 🏠 Pet Adoption Portal
* **Adoption Listings:** Browse profiles of pets looking for a forever home. Filter by breed, age, size, gender, and location.
* **Direct Communication:** Securely message shelters or current owners directly through the app to start the adoption process.
* **Success Stories:** A dedicated space for users to share their heartwarming adoption journeys.

### 🏥 Community & Vet Directory
* **Nearby Services:** Discover verified local veterinarians, animal shelters, pet stores, and grooming salons.
* **Reviews & Ratings:** Share experiences and read reviews to ensure your pet gets the best care.
* **Emergency Contacts:** Quick access to 24/7 emergency pet services.

---

## 🛠️ Tech Stack & Architecture

Paw Finder is built using modern Android development practices:

* **Language:** Kotlin / Java
* **UI Framework:** XML Layouts / Jetpack Compose
* **Database & Backend:** Firebase Firestore (NoSQL database)
* **Authentication:** Firebase Auth (Email, Google sign-in)
* **Storage:** Firebase Cloud Storage (for uploading pet images)
* **Maps API:** Google Maps SDK for Android
* **Local Caching:** Room Database / SharedPreferences

---

## 📸 Screenshots

| Splash Screen | Home / Map View | Pet Profile | Report Missing |
| :---: | :---: | :---: | :---: |
| _Coming Soon_ | _Coming Soon_ | _Coming Soon_ | _Coming Soon_ |

---

## ⚙️ Getting Started

To get a local copy of this project up and running, follow these steps:

### Prerequisites
* **Android Studio** (Koala or newer recommended)
* **Android SDK** (API Level 24 or higher)
* A active **Firebase Project**

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/paw-finder.git
   cd paw-finder
   ```

2. **Add Firebase Configurations**
   * Go to the Firebase Console and create a new project.
   * Add an Android app to your project with package name matching the project.
   * Download the `google-services.json` file.
   * Place the `google-services.json` file inside the `app/` directory: `PawFinder/app/google-services.json`.

3. **Set Up Google Maps API**
   * Obtain an API key from the Google Cloud Console.
   * Enable the Maps SDK for Android.
   * Add your API key to `local.properties`:
     ```properties
     MAPS_API_KEY=YOUR_API_KEY_HERE
     ```

4. **Build & Run**
   * Open the project in Android Studio.
   * Sync Project with Gradle Files.
   * Select a target device (Emulator or Physical device) and click **Run**.

---

## 📁 Project Structure

```
PawFinder/
├── app/                  # Main application module
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/     # Source files (Kotlin/Java code)
│   │   │   └── res/      # Layouts, drawables, values
│   │   └── build.gradle
├── build.gradle          # Root build configuration
└── local.properties      # Local SDK and API key configurations
```
