# Installation

Install Sundial on the child's computer. The child's account should be a standard account: anyone with administrator rights can turn Sundial off.

## Snap

> The snap is waiting for the Snap Store's classic confinement review, so it can't be installed from the store yet. Until then, [build from source](#from-source).

```sh
sudo snap install sundial --classic
```

Sundial needs classic confinement because it hooks into sign-in and ends or locks other users' sessions. Installing it adds a login check, an autostart entry for the agent and a GNOME Shell extension. Removing it takes them out.

## First setup

1. Edit the configuration. Set `name` to the child's Linux account name, and set the hours:
   ```sh
   sudoedit /etc/sundial/config.toml
   ```
2. Check it. This prints each day's hours:
   ```sh
   sudo sundial check-config
   ```
3. Restart Sundial:
   ```sh
   sudo snap restart sundial        # snap
   sudo systemctl restart sundial   # source install
   ```
4. Add a login for each parent (at least 8 characters):
   ```sh
   sudo sundial passwd mom
   ```
5. Open `https://<computer>:8461/`. See [[Parent Web Page]] for the certificate warning.
6. Have the child sign out and back in, so the agent starts. On GNOME the extension loads then too.

If the computer has a firewall, allow the port from your own network only. For example:

```sh
sudo ufw allow from 192.168.1.0/24 to any port 8461 proto tcp
```

## The login check on each distro

| Distro | How it hooks in | What it covers |
|---|---|---|
| Debian, Ubuntu and derivatives | A `pam-auth-update` profile | Every kind of login that uses the common PAM account stack |
| Fedora, openSUSE, Arch and others (snap) | Marked lines in each display manager's PAM file | Graphical sign-ins; console and SSH sessions are ended by the daemon after a 1 minute notice |

On distros that keep PAM files in `/usr/lib/pam.d`, the snap makes a copy in `/etc/pam.d` and deletes it on removal. Tested on Ubuntu 26.04 and Fedora 45.

## From source

You need Rust 1.88 or newer and the GTK 4 development files.

```sh
sudo apt install libgtk-4-dev
git clone https://github.com/kz6fittycent/sundial
cd sundial
cargo build --release
mkdir dist && cp -r target/release/sundial target/release/sundial-agent packaging/* dist/
sudo dist/install.sh
```

A source install adds the login check automatically only where `pam-auth-update` exists. Elsewhere, add the Account lines from `packaging/pam-config` yourself.

Don't mix the two kinds of install. Run `uninstall.sh` before switching to the snap.

## Removing

```sh
sudo snap remove sundial                # snap
sudo dist/uninstall.sh                  # source install
sudo PURGE=1 dist/uninstall.sh          # source install, with settings and history
```

Without `PURGE=1`, `/etc/sundial`, `/var/lib/sundial` and the `sundial-managed` group stay, so a reinstall keeps parent logins and history.
