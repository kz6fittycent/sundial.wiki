# Sundial Server

[Sundial Server](https://github.com/kz6fittycent/sundial-server) is optional. It runs on another computer that stays on, and lets parents see and manage Sundial computers from anywhere, with two-factor sign-in, several computers and several parents. Its own [wiki](https://github.com/kz6fittycent/sundial-server/wiki) covers installing and using it.

Sundial works the same without it. With it:

- The child's computer connects **out** to the server, so nothing needs opening on the child's network. It works at a grandparent's house too.
- Rules, counting, enforcement and the login check stay on the child's computer, and keep working while the server can't be reached.
- The server can only send parent overrides and limits (time, locks, hours). It can't run anything else on the computer.
- Changes made through it are logged on the computer as "by NAME via server".

## Connecting

1. On the server, open **Computers** and press **Add a computer**. It shows a one-time code.
2. On the child's computer:
   ```sh
   sudo sundial pair ADDRESS CODE
   ```
   `ADDRESS` is the server's name or IP; add `:PORT` if it isn't 8461. The code works once, for 15 minutes.

With a self-signed server certificate, the code includes part of its fingerprint, and Sundial pins that certificate. If the server's certificate changes, pair again.

## Disconnecting

```sh
sudo sundial unpair
```

The limits stay in force. Remove the computer on the server too.

## Location

Location is off until a parent turns it on from the server, and only works while the computer is paired. Sundial then asks the OS location service (GeoClue) where the computer is, and the server can show it and name known places such as Home. While it's on, Sundial adds `/etc/geoclue/conf.d/90-sundial.conf`; turning it off or uninstalling Sundial removes it. The computer needs `geoclue-2.0` (`geoclue2` on Fedora). See [Location](https://github.com/kz6fittycent/sundial-server/wiki/Location) in the server wiki.

## Files

| Path | Contents |
|---|---|
| `/etc/sundial/link.json` | The server's address, its pinned certificate and this computer's token (root only) |
| `/var/lib/sundial/link-applied.json` | Which server commands have been applied, so none runs twice |
