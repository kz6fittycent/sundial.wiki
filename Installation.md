# Installation

Install Sundial on the child's computer. The child's account should be a standard account: anyone with administrator rights can turn Sundial off.

Packages are on the [releases page](https://github.com/kz6fittycent/sundial/releases). Pick one way to install; don't mix them.

## Ubuntu 26.04: the PPA

```sh
sudo add-apt-repository ppa:jimmy-tigert/sundial
sudo apt install sundial
```

Updates then come with the system's. The PPA also has [Sundial Server](https://github.com/kz6fittycent/sundial-server). To install without the PPA, download the `.deb` from the releases page and run `sudo apt install ./sundial_*.deb` (no automatic updates).

## Fedora 45: the RPM

Download the `.rpm` from the releases page, then:

```sh
sudo dnf install ./sundial-*.rpm
```

Install the next release the same way: there's no repository yet, so it doesn't update itself.

## Other distros: the snap

The snap needs classic confinement, because it hooks into sign-in and ends or locks other users' sessions. It isn't in the Snap Store yet (classic confinement needs the store's approval), so install the file from the releases page:

```sh
sudo snap install --dangerous --classic ./sundial_*.snap
```

A snap installed from a file doesn't update itself: install the next release the same way.

## What installing does

Every package adds the login check, an autostart entry for the agent, the GNOME Shell extension and the `sundial` service, which starts right away with the example settings. Removing it takes the login check out first, so a managed account can never be locked out by a half-removed Sundial.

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
   sudo systemctl restart sundial   # .deb, .rpm or source install
   sudo snap restart sundial        # snap
   ```
4. Add a login for each parent (at least 8 characters):
   ```sh
   sudo sundial passwd mom
   ```
5. Open `https://<computer>:8461/`. See [[Parent Web Page]] for the certificate warning.
6. Have the child sign out and back in, so the agent starts. On GNOME the extension loads then too.
7. Optional: connect the computer to a [[Sundial Server]], to manage it from anywhere.

If the computer has a firewall, allow the port from your own network only. For example:

```sh
sudo ufw allow from 192.168.1.0/24 to any port 8461 proto tcp
```

## The login check on each distro

| Distro | How it hooks in | What it covers |
|---|---|---|
| Debian, Ubuntu and derivatives | A `pam-auth-update` profile | Every kind of login that uses the common PAM account stack |
| Fedora, openSUSE, Arch and others | Marked lines in each display manager's PAM file | Graphical sign-ins; console and SSH sessions are ended by the daemon after a 1 minute notice |

On distros that keep PAM files in `/usr/lib/pam.d` (Fedora 45), Sundial makes a copy in `/etc/pam.d` with the check added, and deletes it on removal. Tested on Ubuntu 26.04 and Fedora 45.

## From source

You need Rust 1.93 or newer and the GTK 4 development files.

```sh
sudo apt install libgtk-4-dev
git clone https://github.com/kz6fittycent/sundial
cd sundial
cargo build --release
mkdir dist && cp -r target/release/sundial target/release/sundial-agent packaging/* dist/
sudo dist/install.sh
```

A source install adds the login check automatically only where `pam-auth-update` exists. Elsewhere, add the Account lines from `packaging/pam-config` yourself.

## Removing

```sh
sudo apt remove sundial                 # .deb (keeps settings and history)
sudo apt purge sundial                  # .deb, with settings and history
sudo dnf remove sundial                 # .rpm (keeps settings and history)
sudo snap remove sundial                # snap (keeps settings and history)
sudo dist/uninstall.sh                  # source install
sudo PURGE=1 dist/uninstall.sh          # source install, with settings and history
```

Kept settings and history (`/etc/sundial`, `/var/lib/sundial`) and the `sundial-managed` group mean a reinstall keeps parent logins and history.

To switch from one kind of install to another, remove the old one first.
