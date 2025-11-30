# College Management App

A comprehensive Flutter application for managing college student information including login, fees, registration, hostel details, and attendance.

## Features

- **User Authentication**: Secure login with User ID and Password
- **Fees Management**: View fees payment status, amount, and transaction details
- **Semester Registration**: Check registration status for each semester
- **Hostel Information**: 
  - View hostel name and room number for hostel students
  - Apply for hostel change
  - View hostel change application status
  - Mess status for day scholars
- **Attendance Tracking**: View attendance for all subjects with percentage and detailed statistics
- **Dashboard**: Overview of all student information at a glance

## Demo Credentials

The app comes with pre-configured demo users:

1. **Hostel Student:**
   - User ID: `2024CS001`
   - Password: `password123`
   - Course: B.Tech - Computer Science
   - Semester: 3

2. **Day Scholar:**
   - User ID: `2024ME002`
   - Password: `password123`
   - Course: B.Tech - Mechanical Engineering
   - Semester: 5

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK (3.0.0 or higher)

### Installation

1. Clone or download the project
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   flutter pub get
   ```

### Running the App

```bash
flutter run
```

## Project Structure

```
lib/
├── models/          # Data models (User, Fees, Registration, Attendance)
├── services/        # Business logic (Auth, Data management)
├── providers/       # State management (AuthProvider, DataProvider)
├── screens/         # UI screens
│   ├── login_screen.dart
│   ├── home_screen.dart
│   ├── fees_screen.dart
│   ├── registration_screen.dart
│   ├── hostel_screen.dart
│   └── attendance_screen.dart
└── main.dart        # App entry point
```

## Data Storage

The app uses `shared_preferences` for local data storage. All data is stored locally on the device. To connect to a backend API, modify the service files in `lib/services/`.

## Features in Detail

### Login Screen
- User ID and password authentication
- Form validation
- Error handling

### Dashboard
- Student profile overview
- Quick status cards for fees and registration
- Hostel/Day Scholar information
- Navigation to detailed screens

### Fees Screen
- Payment status (Paid/Pending)
- Total amount and paid amount
- Payment date and transaction ID

### Registration Screen
- Semester registration status
- Registration date
- Approval status

### Hostel Screen
- Hostel name and room number
- Hostel change application
- Application status and date
- Mess status for day scholars

### Attendance Screen
- Subject-wise attendance
- Attendance percentage with color coding:
  - Green: ≥75% (Good)
  - Orange: 60-74% (Warning)
  - Red: <60% (Critical)
- Detailed statistics (Attended/Total/Absent classes)

## Technologies Used

- **Flutter**: UI framework
- **Provider**: State management
- **Shared Preferences**: Local data storage
- **Intl**: Date and number formatting

## Future Enhancements

- Backend API integration
- Push notifications
- Offline mode with sync
- Admin panel
- Fee payment integration
- More detailed reports

## License

This project is created for educational purposes.

