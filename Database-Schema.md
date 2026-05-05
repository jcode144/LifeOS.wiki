### Purpose

This page provides an overview of the application’s database structure using Firestore. Its purpose is to outline how data is organized, stored, and accessed across the system, supporting a clear understanding of collections, documents, and relationships. This serves as a reference for developers to maintain consistency, ensure data integrity, and support efficient querying, scalability, and future enhancements.

### Database Diagram

### Collections and Documents

**Users Collection**
* Description: Stores core user profile information, account metadata, and engagement metrics. This collection acts as the central reference for all user-related data across the app.

* Document Structure
```
{
  "email": "string",
  "display_name": "string",
  "photo_url": "string (image path)",
  "uid": "string",
  "created_time": "datetime",

  "tasks_created_count": "integer",
  "habits_created_count": "integer",

  "golden_path_logged": "boolean",
  "golden_path_completed": "integer",

  "is_profile_complete": "boolean",

  "NPSlogin": "integer",

  "phone_number": "string",
  "birthday": "datetime"
}
```
**Tasks Collection**
* Description: Stores individual tasks created by users, including their status, scheduling, and energy level. Each task is linked to a specific user.

* Document Structure
```
{
  "title": "string",
  "details": "string",
  "completed": "boolean",

  "user": "reference (users)",

  "created": "datetime",
  "time_completed": "datetime",
  "due_time": "datetime",

  "notified_1hr": "boolean",

  "energy_level": "string",
  "category": "string",

  "is_essential": "boolean"
}
```


**Habits Collection**
* Description: Stores recurring habits defined by users, including tracking data such as completion history and streaks.

* Document Structure
```
{
  "name": "string",
  "description": "string",
  "frequency": "string",

  "start_date": "datetime",
  "created_at": "datetime",

  "user_ref": "reference (users)",

  "completed_dates": "array<string>",

  "completionrate": "double",
  "current_streak": "integer"
}
```

**NPS Collection**
* Description: Stores user feedback and satisfaction metrics using Net Promoter Score (NPS), including ratings and qualitative feedback.

* Document Structure
```
{
  "user": "reference (users)",
  "rating": "double",
  "improvement": "string",
  "feedback": "string"
}
```

### Fields and Data Types

### JSON Schema