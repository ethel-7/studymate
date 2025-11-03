<div align="center">
  <img src="https://i.imgur.com/5Pe9REQs.jpg" alt="Study Mate Logo" width="150">
  <h1>Study Mate App</h1>
  <p>
    A cross-platform application built with Flutter to provide students with organized and easily accessible resources, courses, and lectures.
  </p>
  <p>
    <a href="https://github.com/your-github-username/StudyMate-App/stargazers"><img src="https://img.shields.io/github/stars/your-github-username/StudyMate-App?style=social" alt="GitHub stars"></a>
    <a href="https://github.com/your-github-username/StudyMate-App/network/members"><img src="https://img.shields.io/github/forks/your-github-username/StudyMate-App?style=social" alt="GitHub forks"></a>
    <a href="https://github.com/your-github-username/StudyMate-App/blob/main/LICENSE"><img src="https://img.shields.io/github/license/your-github-username/StudyMate-App" alt="License"></a>
  </p>
</div>

---

## 🚀 About The Project

The Study Mate App is a comprehensive educational platform designed to support students in their learning journey. Built using the Flutter framework, it offers a seamless experience across multiple platforms, including Android and Web. The app aims to be user-friendly, intuitive, and responsive, providing a centralized hub for study materials, course information, virtual classrooms, and important announcements.

## ✨ Features

-   **📚 Resources:** Explore a rich collection of study materials, including PDFs, previous year question papers, and presentations.
-   **🎓 Courses:** Discover and access various study courses with a single click.
-   **🏫 Classroom:** Participate in virtual classrooms, engage in interactive learning sessions, submit assignments, and track your progress.
-   **🌟 Favorites:** Save your most-used resources, courses, or lectures for quick and easy access.
-   **💻 Video Lectures:** Watch educational lectures from various sources on a wide range of subjects.
-   **📢 Notices & Events:** Stay informed with a dedicated section for the latest announcements, notices, and events.
-   **👤 Profile Management:** Customize your profile, switch between light and dark themes, and provide feedback.
-   **🔒 Authentication:** Secure login and registration using Google Sign-In powered by Firebase Authentication.



## 🛠️ Tech Stack & Tools

-   **Programming Language:** [Dart](https://dart.dev/)
-   **Framework:** [Flutter](https://flutter.dev/)
-   **Backend & Authentication:** [Firebase](https://firebase.google.com/) (Firebase Auth)
-   **State Management:** [GetX](https://pub.dev/packages/get)
-   **Routing:** GetX
-   **Local Storage:** [GetStorage](https://pub.dev/packages/get_storage)
-   **Linting:** [flutter_lints](https://pub.dev/packages/flutter_lints)

## ⚙️ Technical Details

### Architecture
The project follows a feature-first directory structure, organized into modules. This approach, combined with the GetX pattern, promotes clean, scalable, and maintainable code.

### Dependency Management
Services and dependencies are initialized at the application's startup in `lib/di.dart`. GetX is used for dependency injection (`Get.put`), making services like `AuthService` and `FirebaseService` available throughout the app.

### State Management
GetX is employed for state management, providing a reactive and minimalist approach to managing UI state and application logic.

### Routing
Navigation is handled by GetX's routing system. All routes are defined in `lib/app/routes/app_pages.dart`, which allows for named routing and simplified navigation logic.

### Backend Integration
Firebase is the primary backend service. `firebase_options.dart` contains platform-specific configurations for Android and Web. `AuthService` encapsulates Firebase Authentication logic, managing user sessions and authentication state.

## 📂 Project Structure

The project is organized to separate concerns and improve scalability:

```
lib/
├── app/
│   ├── modules/            # Feature modules (e.g., home, profile, course)
│   │   ├── home/
│   │   │   ├── bindings/   # GetX bindings for dependency injection
│   │   │   ├── controllers/# State management logic
│   │   │   └── views/      # UI widgets and screens
│   │   └── ...
│   ├── routes/             # Application routes and pages
│   │   ├── app_pages.dart
│   │   └── app_routes.dart
│   └── services/           # Core services (auth, firebase, storage)
│       ├── auth/
│       ├── box/
│       └── firebase/
├── di.dart                 # Dependency injection setup
└── main.dart               # Application entry point
```

## 🚀 Future Enhancements

-   **Offline Access:** Implement caching for resources and lectures to allow offline access.
-   **Real-time Chat:** Add a real-time chat feature within the Classroom module for better student-teacher interaction.
-   **Push Notifications:** Integrate Firebase Cloud Messaging to send notifications for new events, announcements, or assignment deadlines.
-   **Expanded Platform Support:** Add support for iOS, macOS, and Windows to reach a wider audience.
-   **Advanced Analytics:** Track user engagement with courses and resources to provide personalized recommendations.

## 👨‍💻 About the Developer

This project is developed and maintained by **Natnael Sintayehu**.

Connect with me:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/natnael-sintayehu-84b669254)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ethel-7)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/natnael_sintayehu)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ethel.tech)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://web.facebook.com/profile.php?id=615673207906

---

## ⭐️ Support

If you find this project useful, please give it a ⭐️ to show your support!

## 📝 License

This project is licensed under the MIT License. See the LICENSE file for details.
