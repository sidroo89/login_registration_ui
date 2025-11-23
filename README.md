# Flutter Login & Registration App

A comprehensive Flutter application demonstrating fundamental Flutter concepts through a login and registration system with profile management.

## 📚 Topics Covered

This project demonstrates the following Flutter concepts:

### 1. **Widget Basics**
- ✅ **Scaffold**: Main structure for all screens
- ✅ **Container**: Custom styled containers throughout the app
- ✅ **Text**: Various text widgets with different styles
- ✅ **Column/Row**: Layout arrangements in all screens

### 2. **State Management**
- ✅ **StatefulWidget**: All interactive screens use StatefulWidget
- ✅ **setState()**: Dynamic UI updates on user interaction
- ✅ **UI Redraw**: Real-time updates based on state changes

### 3. **Layouts & Responsiveness**
- ✅ **MediaQuery**: Screen size detection for responsive design
- ✅ **Expanded**: Flexible layouts in rows and columns
- ✅ **Padding**: Responsive padding based on screen size
- ✅ **GridView**: Grid layout in home screen dashboard

### 4. **Input Fields & Forms**
- ✅ **TextFormField**: Email, password, phone, and text inputs
- ✅ **Form Validation**: Real-time validation with error messages
- ✅ **Form Key**: Form state management
- ✅ **Controllers**: TextEditingController for input management

## 🏗️ Project Structure

```
lib/
├── main.dart                   # App entry point and routing
└── screens/
    ├── login_screen.dart       # Login page with form validation
    ├── signup_screen.dart      # Registration with complex validation
    ├── home_screen.dart        # Dashboard with grid layout
    └── profile_screen.dart     # Responsive profile page
```

## 🎨 Features

### Login Screen
- Email and password input fields
- Form validation
- Password visibility toggle
- Remember me checkbox
- Loading state during login
- Social login buttons (UI only)
- Navigation to signup

### Signup Screen
- Multiple input fields (name, email, phone, gender, password)
- Dropdown menu for gender selection
- Complex password validation
- Password strength requirements display
- Confirm password matching
- Terms & conditions acceptance
- Real-time form validation

### Home Screen
- Welcome card with user info
- Statistics display (tasks, projects, progress)
- 8-item grid dashboard with icons
- Recent activity list
- Bottom navigation bar
- Floating action button
- Dialog interactions

### Profile Screen
- Responsive layout using MediaQuery
- Profile statistics (posts, followers, following)
- Follow/unfollow functionality with state update
- Information cards
- Skills section with wrapped chips
- Settings bottom sheet
- Logout confirmation dialog

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.10.0 or higher)
- Dart SDK (included with Flutter)
- Android Studio / VS Code / Any Flutter-compatible IDE

### Installation

1. Clone or navigate to the project directory:
```bash
cd login_registration
```

2. Get dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

### Running on Different Platforms

**Android:**
```bash
flutter run -d android
```

**iOS (macOS only):**
```bash
flutter run -d ios
```

**Web:**
```bash
flutter run -d chrome
```

**Desktop (macOS):**
```bash
flutter run -d macos
```

## 📱 How to Test

### Login Flow
1. Launch the app (starts at Login screen)
2. Enter any email (must contain @)
3. Enter any password (minimum 6 characters)
4. Tap "Login" button
5. App navigates to Home screen

### Signup Flow
1. From Login screen, tap "Sign Up"
2. Fill all required fields:
   - Full Name (min 3 characters)
   - Email (valid email format)
   - Phone (min 10 digits)
   - Gender (select from dropdown)
   - Password (min 8 chars, 1 uppercase, 1 number)
   - Confirm Password (must match)
3. Accept Terms & Conditions
4. Tap "Sign Up"
5. Returns to Login screen with success message

### Home Screen
1. View dashboard cards
2. Tap any grid item to see interaction
3. Tap bottom navigation items
4. Tap Profile icon to navigate to profile
5. Tap FAB (+ button) to see dialog

### Profile Screen
1. View responsive profile layout
2. Tap "Follow" button to see state change
3. Tap "Message" button
4. Tap settings icon for bottom sheet
5. Tap logout icon for confirmation dialog
6. Try rotating device to see responsive design

## 🎯 Learning Objectives

### 1. Understand Widget Hierarchy
- Learn how widgets nest within each other
- Master the concept of widget tree
- Understand parent-child relationships

### 2. State Management
- Learn when to use StatefulWidget vs StatelessWidget
- Understand setState() for UI updates
- Manage form state with controllers

### 3. Responsive Design
- Use MediaQuery for screen dimensions
- Implement responsive padding and font sizes
- Create layouts that work on different screen sizes

### 4. Form Handling
- Implement form validation
- Provide user feedback
- Handle form submission
- Manage multiple text controllers

### 5. Navigation
- Use named routes
- Pass data between screens
- Handle back navigation
- Replace routes in navigation stack

## 📖 Code Highlights

### MediaQuery Example (Profile Screen)
```dart
final mediaQuery = MediaQuery.of(context);
final screenWidth = mediaQuery.size.width;
final isSmallScreen = screenWidth < 360;
final horizontalPadding = isSmallScreen ? 16.0 : 32.0;
```

### setState Example (Login Screen)
```dart
void _handleLogin() async {
  setState(() {
    _isLoading = true;  // Updates UI immediately
  });
  await Future.delayed(Duration(seconds: 2));
  setState(() {
    _isLoading = false;  // Updates UI after delay
  });
}
```

### Form Validation Example (Signup Screen)
```dart
TextFormField(
  validator: (value) {
    if (value == null || value.isEmpty) {
      return 'Please enter your email';
    }
    if (!emailRegex.hasMatch(value)) {
      return 'Please enter a valid email';
    }
    return null;
  },
)
```

### GridView Example (Home Screen)
```dart
GridView.builder(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    crossAxisSpacing: 16,
    mainAxisSpacing: 16,
    childAspectRatio: 1.1,
  ),
  itemCount: items.length,
  itemBuilder: (context, index) => _buildCard(items[index]),
)
```

## 🎨 Customization

### Change Theme Colors
Edit `main.dart`:
```dart
colorScheme: ColorScheme.fromSeed(
  seedColor: Colors.deepPurple,  // Change this
),
```

### Modify Validation Rules
Edit validation logic in respective screen files:
- `login_screen.dart` - Login validation
- `signup_screen.dart` - Signup validation

### Add New Screens
1. Create new file in `lib/screens/`
2. Add route in `main.dart`
3. Navigate using `Navigator.pushNamed()`

## 🐛 Troubleshooting

**Issue: App doesn't run**
```bash
flutter clean
flutter pub get
flutter run
```

**Issue: Hot reload not working**
- Save the file after making changes
- Use `r` in terminal to reload
- Use `R` in terminal to restart

**Issue: Lint errors**
```bash
dart fix --apply
```

## 📚 Additional Resources

- [Flutter Documentation](https://flutter.dev/docs)
- [Flutter Widget Catalog](https://flutter.dev/widgets)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Flutter Cookbook](https://flutter.dev/cookbook)

## 🤝 Contributing

This is a learning project. Feel free to:
- Fork and modify
- Add new features
- Improve existing code
- Share with others learning Flutter

## 📝 License

This project is open source and available for educational purposes.

## ✨ Next Steps

To continue learning, try adding:
1. **Backend Integration**: Connect to a real API
2. **Local Storage**: Save user preferences with SharedPreferences
3. **Authentication**: Implement Firebase Auth
4. **Animation**: Add page transitions and animated widgets
5. **Dark Mode**: Implement theme switching
6. **Testing**: Write unit and widget tests

---

**Happy Coding! 🚀**
