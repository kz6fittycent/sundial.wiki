# Rules

## What counts as use

Sundial checks every 5 seconds. Time counts when the account's session is in the foreground, unlocked and not idle. Idle means no keyboard or mouse for `idle_minutes` with no media playing. The desktop may also report idle itself; GNOME does after its blank-screen delay.

Time asleep doesn't count.

## Sessions and breaks

- After `session_minutes` of active use, a break of `break_minutes` starts.
- Being away for a whole break's length refills the session.
- After a break, the session starts fresh.
- A break that would end outside allowed hours lasts until the hours start again.
- The countdown starts `warn_minutes` before time runs out.

## What wins

From strongest to weakest:

1. A parent lock
2. Extra time or **Allow until**
3. Allowed hours
4. Breaks
5. The session limit

Giving extra time that reaches into a lock, or using **Allow until**, removes the lock. Locking removes extra time.

## Extra time

- Extra time is added to whatever is left, and becomes a clock time. Once given, it runs down even while the child is away.
- Use during extra time still counts. If the session is used up when the extra time ends, the break starts then.

## Taking time

Taking time shortens extra time and the session, but leaves at least the countdown.

## Signing in while blocked

The login screen refuses and gives the reason. If a session appears anyway (SSH, say), it gets a 1 minute notice and is then ended, or locked if `action = "lock"`.
