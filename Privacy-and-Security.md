# Privacy and Security

## What is kept

- **Daily totals** for 70 days with use
- **Activity and window titles** for 14 days with activity, if tracking is on
- **Parent actions and enforcement:** the last 200 entries, and the system journal

This is in `/var/lib/sundial`, which only root can read. Window titles can be personal, for example the name of a video or page. Consider telling your child what is recorded.

Sundial contains no telemetry or cloud service. The web page talks directly to the computer. A [[Sundial Server]] is optional and self-hosted: if you pair one, the computer sends it status and activity, and location only if a parent turns location on there.

## The web page

- HTTPS only, with a self-signed certificate.
- Passwords are stored as argon2 hashes.
- The sign-in cookie is `HttpOnly`, `Secure` and `SameSite=Strict`, and form posts from other sites are refused.
- It is meant for your home network. Don't forward its port to the internet.

## What it can't prevent

Sundial is made for a child with a standard account. It doesn't stop someone who:

- has administrator rights or knows a parent's password,
- starts the computer from a USB drive or edits the disk,
- uses another account or another device.

Set a firmware password and consider disk encryption if that matters to you.

Activity is reported by a program running as the child, so a determined child could tamper with those reports, including idle and lock. Sessions and limits are still held by the daemon.
