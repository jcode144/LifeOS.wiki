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

```tasks```, ```habits```, and ```NPS```: Only tagged users can create, read, write, and delete.

---

## A/B Testing

### SignUp Text or Button

This A/B Test involves changing the navigation to the account creation screen on the login screen from text to a button.

The test is distributed to 50% of users.

<img width="220" height="481" alt="Login_current" src="https://github.com/user-attachments/assets/f7fb839d-266f-44cb-9a7d-c43c2abb6b2d" />
<img width="221" height="480" alt="Login_abtest" src="https://github.com/user-attachments/assets/27abed39-7b57-4a7d-9447-854b4aa35de1" />

### Hypothesis
If the account creation option is presented as a prominent button instead of text, then more users will notice it and create an account, because buttons are more visually recognizable as actions and improve call-to-action visibility.

### Metrics Being Measured
* Number of accounts created per week.
* Click-through rate of the account creation button.
* Successful account creation completion rate.

---

## Remote Configuration

Remote Configuration is used to implement the SignUp Text or Button A/B Test.

Through Remote Configuration, we get a value that is either set to "True" or "False".

If it is set to True, the text widget shows, and the button widget is hidden. Otherwise, the button widget shows, and the text widget is hidden.