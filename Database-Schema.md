### Purpose

This page provides an overview of the application’s database structure using Firestore. Its purpose is to outline how data is organized, stored, and accessed across the system, supporting a clear understanding of collections, documents, and relationships. This serves as a reference for developers to maintain consistency, ensure data integrity, and support efficient querying, scalability, and future enhancements.

### Database Diagram
```mermaid
erDiagram

    USERS {
        string uid 
        string email
        string display_name
        string photo_url
        datetime created_time
        int tasks_created_count
        int habits_created_count
        boolean golden_path_logged
        int golden_path_completed
        boolean is_profile_complete
        int NPSlogin
        string phone_number
        datetime birthday
    }

    TASKS {
        string id 
        string title
        string details
        boolean completed
        datetime created
        datetime time_completed
        datetime due_time
        boolean notified_1hr
        string energy_level
        string category
        boolean is_essential
        string user 
    }

    HABITS {
        string id 
        string name
        string description
        string frequency
        datetime start_date
        datetime created_at
        string user_ref 
        array completed_dates
        float completionratep
        int current_streak
    }

    NPS {
        string id 
        string user 
        float rating
        string improvement
        string feedback
    }

    USERS ||--o{ TASKS : creates
    USERS ||--o{ HABITS : creates
    USERS ||--o{ NPS : submits
```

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

  "completionratep": "double",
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
(note-not all fields were used in the final app)

**Users**
* **email** *(string)* — User’s email address  
* **display_name** *(string)* — Name shown in the UI  
* **photo_url** *(string)* — Profile image URL/path  
* **uid** *(string)* — Unique user ID (from Auth)  
* **created_time** *(datetime)* — Account creation timestamp  
* **tasks_created_count** *(integer)* — Total tasks created  
* **habits_created_count** *(integer)* — Total habits created  
* **golden_path_logged** *(boolean)* — Started onboarding flow  
* **golden_path_completed** *(integer)* — Number of completions  
* **is_profile_complete** *(boolean)* — Profile completion status  
* **NPSlogin** *(integer)* — Tracks login count for NPS trigger  
* **phone_number** *(string)* — User phone number  
* **birthday** *(datetime)* — Date of birth  

**Tasks**
* **title** *(string)* — Task title  
* **details** *(string)* — Task description  
* **completed** *(boolean)* — Completion status  
* **user** *(reference → users)* — Owner of the task  
* **created** *(datetime)* — Creation timestamp  
* **time_completed** *(datetime)* — When task was completed  
* **due_time** *(datetime)* — Due date/time  
* **notified_1hr** *(boolean)* — 1-hour reminder sent flag  
* **energy_level** *(string)* — Effort level (low/medium/high)  
* **category** *(string)* — Task grouping  
* **is_essential** *(boolean)* — Marks priority/importance  

**Habits**
* **name** *(string)* — Habit name  
* **description** *(string)* — Habit details  
* **frequency** *(string)* — Recurrence (daily, weekly, etc.)  
* **start_date** *(datetime)* — Tracking start date  
* **created_at** *(datetime)* — Creation timestamp  
* **user_ref** *(reference → users)* — Owner of the habit  
* **completed_dates** *(array<string>)* — Dates completed  
* **completionratep** *(double)* — Completion percentage  
* **current_streak** *(integer)* — Consecutive completions  

**NPS**
* **user** *(reference → users)* — User providing feedback  
* **rating** *(double)* — NPS score (0–10)  
* **improvement** *(string)* — Suggested improvements  
* **feedback** *(string)* — General comments  

### JSON Schema
Below are the 305Soft JSON schemas for each collection.

**Users Schema**
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Users",
  "description": "Schema for user documents in Firestore",
  "type": "object",
  "properties": {
    "created_time": {
      "description": "The time when the user account was created",
      "type": "string",
      "format": "date-time"
    },
    "display_name": {
      "description": "The display name of the user",
      "type": "string"
    },
    "email": {
      "description": "The email address of the user",
      "type": "string",
      "format": "email"
    },
    "photo_url": {
      "description": "The URL of the user's profile photo",
      "type": "string",
      "format": "uri"
    },
    "uid": {
      "description": "The unique identifier of the user",
      "type": "string"
    },
    "tasks_created_count": {
      "description": "Total number of tasks created by the user",
      "type": "integer",
      "minimum": 0
    },
    "habits_created_count": {
      "description": "Total number of habits created by the user",
      "type": "integer",
      "minimum": 0
    },
    "golden_path_logged": {
      "description": "Indicates if the user started the onboarding flow",
      "type": "boolean"
    },
    "golden_path_completed": {
      "description": "Number of times the onboarding flow was completed",
      "type": "integer",
      "minimum": 0
    },
    "is_profile_complete": {
      "description": "Indicates if the user's profile is complete",
      "type": "boolean"
    },
    "NPSlogin": {
      "description": "Tracks login count for NPS trigger",
      "type": "integer",
      "minimum": 0
    },
    "phone_number": {
      "description": "The user's phone number",
      "type": "string"
    },
    "birthday": {
      "description": "The user's date of birth",
      "type": "string",
      "format": "date-time"
    }
  },
  "required": ["created_time", "display_name", "email", "uid"]
}
```

**Tasks Schema**
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Tasks",
  "description": "Schema for task documents in Firestore",
  "type": "object",
  "properties": {
    "title": {
      "description": "The title of the task",
      "type": "string"
    },
    "details": {
      "description": "Detailed description of the task",
      "type": "string"
    },
    "completed": {
      "description": "Indicates if the task is completed",
      "type": "boolean"
    },
    "user": {
      "description": "Reference to the user who owns the task",
      "type": "string"
    },
    "created": {
      "description": "The time when the task was created",
      "type": "string",
      "format": "date-time"
    },
    "time_completed": {
      "description": "The time when the task was completed",
      "type": "string",
      "format": "date-time"
    },
    "due_time": {
      "description": "The due date and time of the task",
      "type": "string",
      "format": "date-time"
    },
    "notified_1hr": {
      "description": "Indicates if a 1-hour reminder notification was sent",
      "type": "boolean"
    },
    "energy_level": {
      "description": "Energy level required for the task",
      "type": "string"
    },
    "category": {
      "description": "Category of the task",
      "type": "string"
    },
    "is_essential": {
      "description": "Indicates if the task is essential",
      "type": "boolean"
    }
  },
  "required": ["title", "user", "created"]
}
```

**Habits Schema**
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Habits",
  "description": "Schema for habit documents in Firestore",
  "type": "object",
  "properties": {
    "name": {
      "description": "The name of the habit",
      "type": "string"
    },
    "description": {
      "description": "Description of the habit",
      "type": "string"
    },
    "frequency": {
      "description": "How often the habit occurs",
      "type": "string"
    },
    "start_date": {
      "description": "The date when the habit tracking starts",
      "type": "string",
      "format": "date-time"
    },
    "created_at": {
      "description": "The time when the habit was created",
      "type": "string",
      "format": "date-time"
    },
    "user_ref": {
      "description": "Reference to the user who owns the habit",
      "type": "string"
    },
    "completed_dates": {
      "description": "List of dates when the habit was completed",
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "completionratep": {
      "description": "Completion percentage of the habit",
      "type": "number",
      "minimum": 0,
      "maximum": 100
    },
    "current_streak": {
      "description": "Current streak of consecutive completions",
      "type": "integer",
      "minimum": 0
    }
  },
  "required": ["name", "user_ref", "created_at"]
}
```

**NPS Schema**
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "NPS",
  "description": "Schema for NPS feedback documents in Firestore",
  "type": "object",
  "properties": {
    "user": {
      "description": "Reference to the user providing feedback",
      "type": "string"
    },
    "rating": {
      "description": "NPS score given by the user",
      "type": "number",
      "minimum": 0,
      "maximum": 10
    },
    "improvement": {
      "description": "Suggested improvements from the user",
      "type": "string"
    },
    "feedback": {
      "description": "Additional feedback from the user",
      "type": "string"
    }
  },
  "required": ["user", "rating"]
}
```