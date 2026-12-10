# Command Line

These need root and a running daemon, except `check-config` and `passwd`, which don't need the daemon.

| Command | What it does |
|---|---|
| `sudo sundial status` | Time left, breaks, sessions, activity and recent events |
| `sudo sundial grant kid 30` | 30 more minutes, on top of what's left |
| `sudo sundial take kid 15` | 15 minutes less; the countdown is always left |
| `sudo sundial end-break kid` | Fresh session now |
| `sudo sundial allow-until kid 21:30` | Allowed until a time, whatever the rules say |
| `sudo sundial lock kid` | 5 minute countdown, then locked until tomorrow's start |
| `sudo sundial lock kid --now --until 18:00` | 1 minute notice, then locked until a time |
| `sudo sundial clear kid` | Drop parent overrides |
| `sudo sundial check-config` | Check the settings and print each day's hours |
| `sudo sundial passwd mom` | Add or change a parent login |
| `sudo sundial passwd mom --stdin` | The same, reading the password from standard input |
| `sudo sundial passwd mom --delete` | Remove a login |
| `sudo sundial pair ADDRESS CODE` | Connect to a [[Sundial Server]] (the code comes from the server) |
| `sudo sundial unpair` | Disconnect from the server; limits stay in force |

Times are 24-hour `HH:MM`. A time that has already passed today means tomorrow.

Example `status` output:

```
alex: 22 min left, then a break.
  session   39 min of 1 h used
  today     1 h 38 min active, hours 08:00-20:00
  now       Minecraft: Minecraft 1.21.4 - Singleplayer
  activity  Minecraft        54 min
  activity  YouTube          27 min
  session 3 wayland active=true locked=false idle=false
```
