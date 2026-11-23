# How It Works

| Part | Runs as | Job |
|---|---|---|
| `sundial daemon` | root | Counts time, enforces, saves state, serves the web page |
| `sundial-agent` | the child | Shows notices and the countdown; reports the focused window, idle and lock |
| `sundial check-login` | PAM | Refuses sign-in while the account is blocked |
| `sundial` | root | Command line |

The daemon asks systemd-logind for sessions every 5 seconds through `loginctl`, and uses it to end or lock them. Elapsed time is measured with the monotonic clock.

The login check applies only to accounts in the `sundial-managed` group; the daemon adds configured accounts to it. It reads the settings and state files directly, so it works with the daemon down. Other accounts skip it, so a Sundial fault doesn't keep a parent out. If the settings can't be read, managed accounts are refused.

The snap installs a static copy of the check at `/usr/local/sbin/sundial-check-login`, so signing in doesn't depend on the snap being mounted.

## Files

| Path | Contents |
|---|---|
| `/etc/sundial/config.toml` | Settings |
| `/etc/sundial/admins` | Parent logins (argon2 hashes) |
| `/var/lib/sundial/state.json` | Usage, breaks, overrides, activity, log |
| `/var/lib/sundial/tls/` | Web certificate and key |
| `/run/sundial/agent.sock` | Agent connection |
| `/run/sundial/admin.sock` | Command line connection (root only) |

If you edit `state.json` by hand, stop Sundial first, because it writes the file when it stops.
