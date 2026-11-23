# What Your Child Sees

- **At sign-in:** a notification with the time left.
- **15 minutes before the end:** a notification.
- **At the countdown** (5 minutes by default): an urgent notification and this window.

<img src="images/countdown.png" width="422" alt="Countdown window: 4:15 left">

**OK** hides the window. It comes back for the last minute.

When time is up, the account is logged out. Unsaved work in open apps can be lost, which is what the countdown is for. With `action = "lock"` the screen locks and apps stay open.

## At the login screen

Signing in during a break or outside hours is refused with the reason, for example "Break time. Back at 2:05 PM." or "Computer time is over. Back tomorrow at 8:00 AM." Some login screens may not show the text.

## Closing the agent

Closing it doesn't lift any limit. The daemon sends the countdown as a plain desktop notification, and the parent page warns that activity tracking isn't running.
