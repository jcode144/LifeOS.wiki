### Purpose

This page provides an overview of the application’s database structure using Firestore. Its purpose is to outline how data is organized, stored, and accessed across the system, supporting a clear understanding of collections, documents, and relationships. This serves as a reference for developers to maintain consistency, ensure data integrity, and support efficient querying, scalability, and future enhancements.

### Database Diagram

### Collections and Documents

## Users Collection
Stores core user profile information, account metadata, and engagement metrics. This collection acts as the central reference for all user-related data across the app.

`{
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
}`

### Fields and Data Types

### JSON Schema