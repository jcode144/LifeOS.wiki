## Purpose

The document details the configuration and usage of the backend services used in the LifeOS app. 

---

## Authentication

Purpose: Configures and manages authentication in the app.

### Authentication Usage

Authentication is used when a user tries to log in to the app or create an account.

### Authentication Methods
- Email/Password: LifeOS uses email and password authentication for login and account creation.

---

## Cloud Functions

No Cloud Functions are currently in use.

---

## Database Security

These rules are set through FlutterFlow and Firebase.

### Collections with their rules

```users```: Only tagged users can create, read, and write. No one can delete.

```tasks``` and ```habits```: Only tagged users can create, read, write, and delete.


---

## Metrics/Analytics

---

## A/B Testing

---

## Remote Configuration