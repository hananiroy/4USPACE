[2508-PROGCODE]    06    STUDENTNAME
Title: Smart Parking Space Booking System (fypp) - A Flutter-based Mobile Application

How to Use/Setup/Link the System/Prototype/Database/Raw Data:

1. SYSTEM OVERVIEW:
   The fypp system is a comprehensive parking space booking application built with Flutter, featuring user authentication, space management, booking system, and payment integration.

2. PREREQUISITES:
   - Flutter SDK (latest stable version)
   - Android Studio / VS Code
   - Firebase account and project
   - Stripe account for payments
   - Node.js for backend services

3. SETUP INSTRUCTIONS:

   A. Frontend (Flutter App):
   - Navigate to the project root directory
   - Run 'flutter pub get' to install dependencies
   - Configure Firebase in 'lib/firebase_options.dart'
   - Update API keys in 'lib/keys.dart'
   - Run 'flutter run' to launch the app

   B. Backend Services:
   - Navigate to 'functions/' directory
   - Run 'npm install' to install dependencies
   - Configure Firebase Functions
   - Deploy functions using 'firebase deploy --only functions'

   C. Payment Server:
   - Navigate to 'stripe-server/' directory
   - Run 'npm install' to install dependencies
   - Configure Stripe API keys in environment variables
   - Start server with 'node index.js'

   D. Booking Backend:
   - Navigate to 'booking-backend/' directory
   - Run 'npm install' to install dependencies
   - Configure database connection
   - Start server with 'node server.js'

4. DATABASE CONFIGURATION:
   - Firebase Firestore for user data and postings
   - Firebase Authentication for user management
   - Local SQLite for offline data storage
   - Cloud Functions for server-side operations

5. SYSTEM ARCHITECTURE:
   - Frontend: Flutter (Dart)
   - Backend: Node.js with Express
   - Database: Firebase Firestore + SQLite
   - Authentication: Firebase Auth
   - Payments: Stripe API
   - Cloud Services: Firebase Functions

6. KEY FEATURES:
   - User registration and authentication
   - Space posting and management
   - Real-time booking system
   - Payment processing
   - Admin dashboard
   - Review and rating system
   - Location-based search
   - Push notifications

7. FILE STRUCTURE:
   - lib/: Main Flutter application code
   - android/: Android-specific configurations
   - ios/: iOS-specific configurations
   - functions/: Firebase Cloud Functions
   - stripe-server/: Payment processing server
   - booking-backend/: Booking management server

8. TESTING:
   - Run 'flutter test' for unit tests
   - Test on both Android and iOS devices
   - Verify payment flow with Stripe test keys
   - Test Firebase functions locally

9. DEPLOYMENT:
   - Build APK: 'flutter build apk --release'
   - Build iOS: 'flutter build ios --release'
   - Deploy to Firebase: 'firebase deploy'
   - Deploy to app stores via respective platforms

10. TROUBLESHOOTING:
    - Check Firebase configuration
    - Verify API keys and permissions
    - Ensure all dependencies are installed
    - Check network connectivity for backend services
    - Review Firebase console for function logs

For additional support, refer to the project documentation and Firebase console logs.


