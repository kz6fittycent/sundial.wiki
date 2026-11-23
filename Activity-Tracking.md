# Activity Tracking

The agent in the child's session reads the focused window every 5 seconds. Time is recorded only while the session is in use.

<img src="images/activity.png" width="600" alt="Today's activity with top titles and the last 7 days">

- **Games and apps** are named by their window. Minecraft is recognized by name.
- **Sites** are recognized from the browser tab's title: YouTube, Netflix, Disney+, Twitch, Prime Video, Hulu, Max, Paramount+, Peacock, Crunchyroll, Pluto TV, Tubi, TikTok, Roblox, Spotify and Discord. Other pages are **Web browsing**.
- **Top titles** shows the most-used window or page titles. Up to 40 titles per activity per day are kept; the rest are added to "(other)".

Add names of your own in [[Configuration]]. Only the window in front counts: a video in a background tab while a game is in front counts as the game.

Matching goes by titles, so it can be wrong. A page with "YouTube" in its title counts as YouTube.

## Desktops

| Desktop | Window in front | Idle | Locked |
|---|---|---|---|
| GNOME | Sundial's Shell extension | logind; Mutter | logind; GNOME screensaver |
| KDE Plasma | A KWin script loaded at sign-in | `org.freedesktop.ScreenSaver` | logind; Plasma locker |
| Cinnamon, MATE, Xfce (X11) | X11 active window | X11 screensaver extension | logind; the desktop's screensaver |
| Other X11 sessions | X11 active window | X11 screensaver extension | logind |

Limits, logout and the login check don't depend on the desktop.

On GNOME, the agent turns the Sundial extension back on if it is disabled. This also turns the "user extensions" switch back on for that account.

## Turning it off

Set `track_activity = false` for the account. Limits keep working. Records already made aren't deleted right away.
