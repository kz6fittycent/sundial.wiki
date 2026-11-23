# Configuration

Settings are in `/etc/sundial/config.toml`. Run `sudo sundial check-config` after editing.

Sundial reloads the file when it changes. If the new file has an error, the previous settings stay in force and the error is listed under Recent on the [[Parent Web Page]]. Changes to `[web]` need a restart.

## Example

```toml
[web]
enabled = true
listen = "0.0.0.0:8461"

[[user]]
name = "kid"
session_minutes = 60
break_minutes = 120
warn_minutes = 5
action = "logout"
track_activity = true
idle_minutes = 5

[user.schedule]
default = "08:00-20:00"
fri = "08:00-22:00"
sat = "08:00-22:00"
```

## `[web]`

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Run the parent web page |
| `listen` | `"0.0.0.0:8461"` | Address and port |

## `[[user]]`

Add one block per account.

| Setting | Default | Meaning |
|---|---|---|
| `name` | required | Linux account name |
| `session_minutes` | `60` | Active minutes before a break; `0` = no session limit |
| `break_minutes` | `120` | Break length; must be above 0 when there is a session limit |
| `warn_minutes` | `5` | Countdown length |
| `action` | `"logout"` | `"logout"` ends the sessions; `"lock"` locks the screen, and locks it again while time is up |
| `track_activity` | `true` | Record which app or site is in front |
| `idle_minutes` | `5` | No input for this long, with no media playing, isn't counted |

## `[user.schedule]`

Keys are `mon` to `sun`, plus `default` for days not listed. Values are `"HH:MM-HH:MM"`, or `"none"` for no access that day.

- Leaving the schedule out allows all day, every day. So does a day with no entry when there is no `default`.
- Hours can't cross midnight. Use `24:00` for the end of a day.
- Days that meet at midnight (`24:00` then `00:00`) count as one stretch.

## `[[activity]]`

Name your own activities. These are checked before the built-in ones. Each pattern is matched anywhere in the app's id, name or window title, ignoring case.

```toml
[[activity]]
name = "Roblox"
match = ["sober", "roblox"]
```

## Editing from the web page

Saving **Hours & limits** rewrites that account's limits and schedule. Comments elsewhere are kept, but a comment inside the replaced schedule is not. The previous file is saved as `config.toml.bak`.
