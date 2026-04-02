## Happiness
Measures how users feel about the product.

### Key Metrics
- **User Satisfaction Score (CSAT)**  
  Measures how satisfied users are with the app, typically via a rating (e.g., 1–5).

- **Net Promoter Score (NPS)**  
  Measures how likely users are to recommend the app to others.

- **App Store Ratings & Reviews**  
  Reflects overall user sentiment and perceived value.

### How These Metrics Are Collected
- In-app surveys after key actions or milestones  
- Periodic feedback prompts (e.g., weekly/monthly check-ins)  
- App store review scraping and sentiment analysis  
- Email or push notification surveys  


---

## Engagement
Measures how actively users interact with the app.

### Key Metrics
- **Daily Active Users (DAU)**  
  Number of users who open the app daily.

- **Session Length**  
  Average time spent in the app per session.

- **Tasks/Habits Interactions per Day**  
  Number of tasks completed or habits logged per user.

- **Feature Usage Rate**  
  Percentage of users using core features (tasks, habits, reminders).

### What They Mean
- High engagement indicates users find the app useful in their daily lives  
- Low engagement may signal friction or lack of value

### How These Metrics Are Collected
- Event tracking (e.g., task_completed, habit_logged)  
- Session tracking via analytics tools (Firebase, Mixpanel, Amplitude)  
- Feature tagging to monitor usage frequency  


---

## Adoption
Measures how new users start using the product.

### Key Metrics
- **New User Signups**  
  Number of users creating accounts.

- **Onboarding Completion Rate**  
  Percentage of users who finish onboarding flow.

- **Time to First Action**  
  Time it takes for a user to complete their first task or habit.

- **Feature Adoption Rate**  
  Percentage of new users who use a core feature within their first session/day.

### What They Mean
- High adoption means onboarding is effective and intuitive  
- Slow adoption indicates confusion or friction early on

### How These Metrics Are Collected
- Funnel tracking (signup → onboarding → first task)  
- Event logging for onboarding steps  
- Timestamp comparisons for first meaningful action  


---

## Retention
Measures whether users come back over time.

### Key Metrics
- **Day 1 / Day 7 / Day 30 Retention**  
  Percentage of users returning after their first use.

- **Habit Streak Length / Consistency**  
  Tracks how consistently users maintain habits.

- **Weekly Active Users (WAU) / Monthly Active Users (MAU)**  
  Measures ongoing usage over time.

- **Churn Rate**  
  Percentage of users who stop using the app.

### What They Mean
- Strong retention = long-term value and habit formation  
- Poor retention = users are not integrating the app into daily life

### How These Metrics Are Collected
- Cohort analysis (tracking users over time)  
- Login/session tracking  
- Habit streak tracking from database  
- Monitoring inactivity periods  


---

## Task Success
Measures how effectively users accomplish their goals.

### Key Metrics
- **Task Completion Rate**  
  Percentage of tasks completed vs created.

- **Overdue Task Rate**  
  Percentage of tasks not completed by their due time.

- **Time to Complete Tasks**  
  Average time between task creation and completion.

- **Error Rate / Failed Actions**  
  Instances where users attempt but fail to complete an action.

### What They Mean
- High success = users are productive and achieving goals  
- Low success = friction, poor UX, or unrealistic task management

### How These Metrics Are Collected
- Backend tracking of task states (created, completed, overdue)  
- Timestamp comparisons for duration metrics  
- Error logging and failed event tracking  
- UI interaction tracking (e.g., abandoned flows)  
