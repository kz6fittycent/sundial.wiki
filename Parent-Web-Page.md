# Parent Web Page

Open `https://<computer>:8461/` on the home network and bookmark it. The page is served by the child's computer, so it is unavailable while that computer is off or asleep.

## The certificate warning

The certificate is self-signed, so your browser warns you once. To check that you reached the right computer, compare the fingerprint in the browser with the one in Sundial's log:

```sh
sudo snap logs sundial -n 50                            # snap
sudo journalctl -u sundial | grep SHA-256               # source install
```

## Signing in

<img src="images/sign-in.png" width="360" alt="Parent sign-in form">

Logins are Sundial's own, made with `sudo sundial passwd NAME`. A sign-in lasts 30 days, but restarting Sundial or the computer signs everyone out. After 5 wrong passwords, that address waits 15 minutes. Deleting a login signs it out everywhere:

```sh
sudo sundial passwd NAME --delete
```

## An account's card

The label by the name is **Allowed**, **Time almost up**, **On a break**, **Outside hours** or **Locked by parent**. The page reloads every 30 seconds unless you are using a control.

<img src="images/break.png" width="600" alt="An account that is on a break">

| Control | What it does |
|---|---|
| **+15 min**, **+30 min**, **+1 hour** | Adds time after whatever is left; works during a break or outside hours too |
| **−15 min** | Takes time away, but always leaves the countdown |
| **End break** / **Reset session** | Starts a fresh session |
| **Allow until** | Allows use until a time, whatever the rules say |
| **Lock** | Locks in 5 minutes with a countdown, or now with a 1 minute notice, until tomorrow's start or for 30 minutes to 2 hours |
| **Clear parent overrides** | Drops extra time and locks (shown when there are any) |

[[Rules]] explains how these interact.

## Usage chart

Active time per day for 14 days, or per week (Sunday to Saturday) for 8 weeks.

<img src="images/usage-week.png" width="300" alt="Active time per week">

## Hours & limits

<img src="images/settings.png" width="600" alt="Hours and limits editor">

Unchecking a day means no access that day. A stop time of midnight means the end of that day. **Minutes on** = 0 turns off the session limit; the hours still apply.

## Recent

Parent actions and what Sundial did, newest first.

<img src="images/recent.png" width="600" alt="Recent actions">

## On a phone

The layout fits a phone and follows its light or dark setting.

<img src="images/phone-dark.png" width="300" alt="The page on a phone in dark mode">
