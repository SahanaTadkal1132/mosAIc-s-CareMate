# CareMate Firebase Backend Service

This document provides comprehensive usage examples for the Firebase backend service in your CareMate Flutter app.

## Setup

The Firebase service is already configured and ready to use. Simply import it in your Dart files:

```dart
import 'package:caremate/services/firebase_service.dart';
```

## Authentication Examples

### Sign Up New User
```dart
try {
  final user = await FirebaseService().signUp(
    email: 'user@example.com',
    password: 'securePassword123',
    name: 'John Doe',
    phone: '1234567890',
  );
  print('User created: ${user.uid}');
} catch (e) {
  print('Sign up failed: $e');
}
```

### Sign In Existing User
```dart
try {
  final user = await FirebaseService().signIn(
    email: 'user@example.com',
    password: 'securePassword123',
  );
  print('User signed in: ${user.uid}');
} catch (e) {
  print('Sign in failed: $e');
}
```

### Sign Out
```dart
try {
  await FirebaseService().signOut();
  print('User signed out successfully');
} catch (e) {
  print('Sign out failed: $e');
}
```

### Password Reset
```dart
try {
  await FirebaseService().resetPassword(email: 'user@example.com');
  print('Password reset email sent');
} catch (e) {
  print('Password reset failed: $e');
}
```

## User Profile Examples

### Create User Profile
```dart
try {
  await FirebaseService().createUserProfile(
    userId: 'user_id_here',
    email: 'user@example.com',
    name: 'John Doe',
    phone: '1234567890',
    age: 65,
    gender: 'Male',
    preferredLanguage: 'English',
  );
  print('User profile created');
} catch (e) {
  print('Failed to create profile: $e');
}
```

### Get User Profile
```dart
try {
  final profile = await FirebaseService().getUserProfile();
  if (profile != null) {
    print('User name: ${profile['name']}');
    print('User age: ${profile['age']}');
  }
} catch (e) {
  print('Failed to get profile: $e');
}
```

### Update User Profile
```dart
try {
  await FirebaseService().updateUserProfile(
    name: 'John Smith',
    age: 66,
    preferredLanguage: 'Spanish',
  );
  print('Profile updated successfully');
} catch (e) {
  print('Failed to update profile: $e');
}
```

## Medicine Management Examples

### Add Medicine
```dart
try {
  final medicineId = await FirebaseService().addMedicine(
    name: 'Aspirin 100mg',
    purpose: 'Pain relief and heart health',
    description: 'Take with food to avoid stomach upset',
    timeSlot: 'Pre-Breakfast',
    scheduledTime: '7:00 AM',
    photoUrl: 'https://example.com/aspirin.jpg', // Optional
    isCompleted: false,
  );
  print('Medicine added with ID: $medicineId');
} catch (e) {
  print('Failed to add medicine: $e');
}
```

### Get All Medicines
```dart
try {
  final medicines = await FirebaseService().getMedicines();
  for (final medicine in medicines) {
    print('Medicine: ${medicine['name']} at ${medicine['timeSlot']} (${medicine['scheduledTime']})');
    print('Completed: ${medicine['isCompleted']}');
  }
} catch (e) {
  print('Failed to get medicines: $e');
}
```

### Get Medicines by Time Slot
```dart
try {
  final medicines = await FirebaseService().getMedicinesByTimeSlot(
    timeSlot: 'Pre-Breakfast',
  );
  print('Found ${medicines.length} medicines for Pre-Breakfast');
} catch (e) {
  print('Failed to get medicines by time slot: $e');
}
```

### Update Medicine
```dart
try {
  await FirebaseService().updateMedicine(
    medicineId: 'medicine_id_here',
    name: 'Aspirin 100mg',
    timeSlot: 'Post-Breakfast',
    scheduledTime: '9:00 AM',
    isCompleted: true,
  );
  print('Medicine updated successfully');
} catch (e) {
  print('Failed to update medicine: $e');
}
```

### Toggle Medicine Compliance
```dart
try {
  await FirebaseService().toggleMedicineCompliance(
    medicineId: 'medicine_id_here',
    isCompleted: true,
  );
  print('Medicine marked as taken');
} catch (e) {
  print('Failed to update compliance: $e');
}
```

### Get Medicine Compliance Overview
```dart
try {
  final overview = await FirebaseService().getMedicineComplianceOverview();
  print('Compliance Rate: ${overview['complianceRate'].toStringAsFixed(1)}%');
  print('Completed: ${overview['completedMedicines']}/${overview['totalMedicines']}');
} catch (e) {
  print('Failed to get compliance overview: $e');
}
```

### Update Time Slot Schedule
```dart
try {
  await FirebaseService().updateTimeSlotSchedule(
    timeSlot: 'Pre-Breakfast',
    scheduledTime: '7:30 AM',
  );
  print('Time slot schedule updated');
} catch (e) {
  print('Failed to update time slot: $e');
}
```

### Delete Medicine
```dart
try {
  await FirebaseService().deleteMedicine(medicineId: 'medicine_id_here');
  print('Medicine deleted successfully');
} catch (e) {
  print('Failed to delete medicine: $e');
}
```

## Appointment Management Examples

### Add Appointment
```dart
try {
  final appointmentId = await FirebaseService().addAppointment(
    doctorName: 'Dr. Sarah Wilson',
    hospitalName: 'City General Hospital',
    date: DateTime(2024, 12, 15),
    time: '10:00 AM',
    notes: 'Annual checkup - bring previous test results',
    title: 'Annual Physical Exam', // Optional, auto-generated if not provided
  );
  print('Appointment added with ID: $appointmentId');
} catch (e) {
  print('Failed to add appointment: $e');
}
```

### Get All Appointments
```dart
try {
  final appointments = await FirebaseService().getAppointments();
  for (final appointment in appointments) {
    print('Appointment: ${appointment['title']} on ${appointment['date']}');
  }
} catch (e) {
  print('Failed to get appointments: $e');
}
```

### Get Upcoming Appointments (Next 7 Days)
```dart
try {
  final upcomingAppointments = await FirebaseService().getUpcomingAppointments();
  print('You have ${upcomingAppointments.length} upcoming appointments');
} catch (e) {
  print('Failed to get upcoming appointments: $e');
}
```

## Special Days Management Examples

### Add Special Day
```dart
try {
  final specialDayId = await FirebaseService().addSpecialDay(
    personName: 'Sarah Johnson',
    occasion: 'Birthday',
    date: DateTime(2024, 6, 15),
    description: 'Don\'t forget the cake and flowers!',
    title: 'Sarah\'s 30th Birthday', // Optional, auto-generated if not provided
  );
  print('Special day added with ID: $specialDayId');
} catch (e) {
  print('Failed to add special day: $e');
}
```

### Get Upcoming Special Days (Next 30 Days)
```dart
try {
  final upcomingSpecialDays = await FirebaseService().getUpcomingSpecialDays();
  for (final specialDay in upcomingSpecialDays) {
    print('${specialDay['title']} on ${specialDay['date']}');
  }
} catch (e) {
  print('Failed to get upcoming special days: $e');
}
```

## Guardian Management Examples

### Add Guardian
```dart
try {
  final guardianId = await FirebaseService().addGuardian(
    name: 'Jane Doe',
    relationship: 'Daughter',
    phone: '0987654321',
    email: 'jane@example.com',
    address: '123 Main St, City, State',
  );
  print('Guardian added with ID: $guardianId');
} catch (e) {
  print('Failed to add guardian: $e');
}
```

### Get All Guardians
```dart
try {
  final guardians = await FirebaseService().getGuardians();
  for (final guardian in guardians) {
    print('Guardian: ${guardian['name']} (${guardian['relationship']})');
  }
} catch (e) {
  print('Failed to get guardians: $e');
}
```

## Authentication State Listening

### Listen to Auth State Changes
```dart
FirebaseService().authStateChanges.listen((user) {
  if (user != null) {
    print('User is signed in: ${user.uid}');
    // Navigate to home screen
  } else {
    print('User is signed out');
    // Navigate to login screen
  }
});
```

### Check Current Auth State
```dart
final firebaseService = FirebaseService();

if (firebaseService.isSignedIn) {
  print('Current user: ${firebaseService.currentUserEmail}');
} else {
  print('No user signed in');
}
```

## Error Handling Best Practices

### Comprehensive Error Handling
```dart
Future<void> handleUserSignIn(String email, String password) async {
  try {
    final user = await FirebaseService().signIn(
      email: email,
      password: password,
    );
    
    // Success - navigate to home
    print('Welcome ${user.displayName}!');
    
  } on Exception catch (e) {
    // Handle specific Firebase errors
    String errorMessage = e.toString();
    
    if (errorMessage.contains('user-not-found')) {
      // Show "No account found" message
    } else if (errorMessage.contains('wrong-password')) {
      // Show "Incorrect password" message
    } else if (errorMessage.contains('network-request-failed')) {
      // Show "Check internet connection" message
    } else {
      // Show generic error message
    }
    
    print('Sign in error: $errorMessage');
  }
}
```

## Firestore Collections Structure

The Firebase service creates the following collections in Firestore:

### **users** Collection
User profile information with extended data:
```dart
{
  'email': 'user@example.com',
  'name': 'John Doe',
  'phone': '+1234567890',
  'age': 65,
  'gender': 'Male',
  'preferredLanguage': 'English',
  'healthConditions': [
    {
      'name': 'Diabetes',
      'severity': 'Moderate',
      'diagnosed_date': '2020-03-15T00:00:00.000Z',
      'notes': 'Type 2, managed with medication'
    }
  ],
  'preferences': {
    'language': 'English',
    'wake_time': '07:00',
    'sleep_time': '22:00',
    'interests': ['Gardening', 'Reading']
  },
  'voiceSettings': {
    'speech_speed': 1.0,
    'voice_gender': 'Female',
    'conversation_style': 'Friendly'
  },
  'notificationSettings': {
    'medicine_reminders': true,
    'appointment_reminders': true,
    'daily_check_ins': true,
    'emergency_alerts': true,
    'sound_preference': 'Gentle Bell',
    'enable_quiet_hours': true,
    'quiet_hours_start': '22:00',
    'quiet_hours_end': '07:00'
  },
  'createdAt': Timestamp,
  'updatedAt': Timestamp
}
```

### **medicines** Collection
Medicine records with time slots and compliance tracking:
```dart
{
  'userId': 'user_id',
  'name': 'Aspirin 100mg',
  'purpose': 'Pain relief and heart health',
  'description': 'Take with food',
  'timeSlot': 'Pre-Breakfast', // Pre-Breakfast, Post-Breakfast, etc.
  'scheduledTime': '7:00 AM',
  'photoUrl': 'https://example.com/photo.jpg', // Optional
  'isCompleted': false,
  'createdAt': Timestamp,
  'updatedAt': Timestamp
}
```

### **appointments** Collection
Appointment records with doctor and hospital information:
```dart
{
  'userId': 'user_id',
  'doctorName': 'Dr. Sarah Wilson',
  'hospitalName': 'City General Hospital',
  'title': 'Annual Physical Exam',
  'date': Timestamp,
  'time': '10:00 AM',
  'notes': 'Bring previous test results',
  'createdAt': Timestamp,
  'updatedAt': Timestamp
}
```

### **special_days** Collection
Special days/events with person and occasion details:
```dart
{
  'userId': 'user_id',
  'personName': 'Sarah Johnson',
  'occasion': 'Birthday',
  'title': 'Sarah\'s Birthday',
  'date': Timestamp,
  'description': 'Don\'t forget the cake!',
  'type': 'birthday', // For backward compatibility
  'createdAt': Timestamp,
  'updatedAt': Timestamp
}
```

### **guardians** Collection
Guardian contact information:
```dart
{
  'userId': 'user_id',
  'name': 'Jane Doe',
  'relationship': 'Daughter',
  'phone': '+0987654321',
  'email': 'jane@example.com',
  'address': '123 Main St, City, State',
  'createdAt': Timestamp,
  'updatedAt': Timestamp
}
```

Each document includes:
- User-specific data (linked by userId)
- Timestamps (createdAt, updatedAt)
- All required and optional fields as specified
- Backward compatibility with existing field names

## Security Notes

1. **Authentication Required**: All CRUD operations require user authentication
2. **User Isolation**: Each user can only access their own data
3. **Error Logging**: All operations include debug logging for troubleshooting
4. **Input Validation**: Service handles null values and provides sensible defaults
5. **Network Handling**: Proper error messages for network-related issues

## Integration with Existing App

To integrate with your existing authentication screens, update your login/signup handlers:

```dart
// In your login screen
Future<void> _handleLogin() async {
  try {
    await FirebaseService().signIn(
      email: _emailController.text,
      password: _passwordController.text,
    );
    // Navigate to home dashboard
    Navigator.pushNamedAndRemoveUntil(
      context,
      '/home-dashboard',
      (route) => false,
    );
  } catch (e) {
    // Show error message
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text(e.toString())),
    );
  }
}
```

This Firebase service provides a complete backend solution for your CareMate app with proper error handling, logging, and type safety.
