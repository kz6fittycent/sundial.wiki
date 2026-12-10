# Troubleshooting

Start with the log:

```sh
sudo journalctl -u sundial --since today     # .deb, .rpm or source install
sudo snap logs sundial -n 100                # snap
```

## The page won't open

1. **Is the computer awake?** Closing a laptop's lid usually suspends it, and the page goes with it. Check with `ping <computer>`.
2. **Is Sundial running?** `sudo snap services sundial`, or `systemctl status sundial`.
3. **Is it listening?** `sudo ss -ltnp | grep 8461`. If not, look for `web server stopped` in the log, then restart Sundial.
4. **Firewall:** allow port 8461 from your network.
5. Use `https://`, not `http://`.

## The browser warns about the certificate

That is expected. See [[Parent Web Page]].

## "Too many tries"

Wait 15 minutes. To reset a password, run `sudo sundial passwd NAME`.

## I was signed out

Restarting Sundial or the computer signs parents out.

## "Activity tracking isn't running"

- **The agent isn't connected:** sign the child out and back in.
- **The agent can't see the window in front:** on GNOME the extension loads at the next sign-in. On Wayland desktops other than GNOME and Plasma, tracking may not be available.

## Time isn't counting

Check the session line in `sudo sundial status`. Time doesn't count when `active=false`, `locked=true` or `idle=true`, or when the page says **Idle** or **Screen locked**.

## A settings change did nothing

Run `sudo sundial check-config`, and look for `config not reloaded` in the log. Changes to `[web]` need a restart.

## The child can't sign in

`sudo sundial status` gives the reason. To let them in, run `sudo sundial grant kid 30`. If the login screen says Sundial can't read its settings, fix what `check-config` reports.

## The server shows the computer offline

Look for `server link:` in the computer's log. Limits keep working while it's offline; changes made on the server are applied when it reconnects, unless they expired. If the server's certificate changed, pair again: see [[Sundial Server]].

## History disappeared

If the state file can't be read, Sundial starts fresh and renames the old one to `/var/lib/sundial/state.json.bad`.
