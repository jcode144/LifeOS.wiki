[LifeOS Heart Framework](https://docs.google.com/presentation/d/1UNMpa46GYfoUQghHTcHfi7cyNXX8xTqsGqum7ubgU2M/edit?usp=sharing)
<img width="1100" height="800" alt="HEART Framework (1)" src="https://github.com/user-attachments/assets/5eb251b6-7c72-48f0-b45f-ef1a519d4404" />


---

## Happiness

### Key Metrics
- **% of Positive Feedback (5-Star Reviews)**  
  The percentage of user ratings that are 5 stars, indicating strong satisfaction.

- **Net Promoter Score (NPS)**  
  Measures how likely users are to recommend the app to others.

- **Feature Satisfaction**  
  Measures how satisfied users are with specific features of the app.

### How These Metrics Are Collected
- Firebase Analytics for in-app feedback events and survey triggers  
- App store ratings and review aggregation  
- In-app surveys tied to feature usage events  


---

## Engagement

### Key Metrics
- **DAU (Daily Active Users)**  
  Number of users who engage with the app each day.

- **Average Session Duration**  
  The average amount of time users spend in the app per session.

- **Percentage of Users Who Interact with a Certain Feature (CTR)**  
  The proportion of users who engage with a specific feature compared to total users.

### How These Metrics Are Collected
- Firebase Analytics automatic tracking of active users (DAU)  
- Session tracking via Firebase Analytics  
- Custom event tracking (e.g., feature_click, task_interaction) to measure CTR  


---

## Adoption

### Key Metrics
- **Number of New Users per Week**  
  Total count of new users signing up each week.

- **First Task and Habit Creation**  
  Tracks whether new users create their first task or habit after onboarding.

### How These Metrics Are Collected
- Firebase Analytics user acquisition and new user tracking  
- Funnel tracking using Firebase events (signup → first task/habit)  
- Custom events for first meaningful action  


---

## Retention

### Key Metrics
- **Retention Rate (Day 1, Day 7, Day 30)**  
  Percentage of users who return to the app after their first use on specific days.

- **User Streak Length / Habit Consistency**  
  Measures how consistently users maintain habits over time.

- **Weekly Active Users (WAU) / Monthly Active Users (MAU)**  
  Number of users who engage with the app weekly or monthly.

- **Churn Rate (Users Who Stop Using the App)**  
  Percentage of users who stop using the app over a given period.

### How These Metrics Are Collected
- Firebase Analytics cohort and retention reports  
- Event tracking for recurring habit activity  
- Active user metrics (WAU/MAU) from Firebase dashboards  
- Identifying churn via inactivity windows in Firebase data  


---

## Task Success

### Key Metrics
- **Task Completion Rate**  
  Percentage of tasks that are completed by users.

- **Time to Complete Tasks**  
  The average time between task creation and completion.

- **Error Rate**  
  Frequency of errors users encounter when completing tasks.

- **Drop-off Rate**  
  Percentage of users who start but do not complete a task or workflow.

### How These Metrics Are Collected
- Firebase Analytics custom events (task_created, task_completed)  
- Timestamp analysis using Firebase event data  
- Error logging through Firebase Crashlytics / Analytics events  
- Funnel analysis in Firebase to track drop-offs between steps  