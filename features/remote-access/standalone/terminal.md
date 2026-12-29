---
title: Set up HexOS Anywhere in the terminal
description: Install the anywhere command on Linux or macOS, sign in, and give your apps their own web addresses without Docker
published: false
date: 2026-12-22T00:00:00.000Z
tags: hexos anywhere, remote access, terminal, command line, cli, linux, macos, systemd
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Set up HexOS Anywhere in the terminal

<!--
Before publishing:
- The installer and the downloads are in github.com/eshtek/hexos-apps, which is public since 2026-12-18.
- The command in "Install the anywhere command" was run as written against release 0.5.2 on macOS (Apple silicon). Release 0.5.1 was installed the same way on Ubuntu (x86-64) and on Linux ARM64. An Intel Mac has not been tried.
- The commands below were run on Debian 13 against the development service. Signing in, `status`, `list` and `doctor` were also run against the public service.
- anywhere games gives a game server its address and ports. Confirm that game traffic is carried before this goes out.
-->

The `anywhere` command sets up HexOS Anywhere on Linux or macOS without Docker. It does everything the Anywhere web page does. This guide installs it, signs in, and gives an app its own web address.

It doesn't need root, and there is nothing else to install. If your system runs Docker and you prefer a web page, see [Docker Compose](/features/remote-access/standalone/docker-compose).

## Before you start

> **Requirement:** You need a HexOS account and an Anywhere license. You can buy a license at [hexos.com/anywhere](https://hexos.com/anywhere).
{.is-success}

- The machine stays on and can reach the internet.
- You know the local address of each app you want to add: an IP address and a port, such as `192.168.1.10:8096`. See [Local address](/features/remote-access/standalone#local-address).

## Install the anywhere command

1. Run:

```
curl -fsSL https://raw.githubusercontent.com/eshtek/hexos-apps/main/install.sh | sh
```

2. Check that it runs:

```
anywhere version
```

The command prints its version.

The installer works on Linux and macOS, on Intel or AMD (x86-64) and on ARM64 machines such as a Raspberry Pi or an Apple silicon Mac. It downloads the program for your system and checks the download before it installs anything.

The program goes in `/usr/local/bin` when your user can write there, and in `~/.local/bin` when not. If that folder is not on your `PATH`, the installer adds it for bash and zsh. Open a new terminal afterwards. In any other shell, add the folder yourself or run the program by the full path the installer prints.

To choose the folder yourself, set `ANYWHERE_INSTALL_DIR`:

```
curl -fsSL https://raw.githubusercontent.com/eshtek/hexos-apps/main/install.sh | ANYWHERE_INSTALL_DIR=/opt/bin sh
```

## Update the anywhere command

```
anywhere --update
```

The command installs the latest version and restarts the service. Your sign-in and your apps are kept. Your addresses can stop answering for up to a minute.

Version 0.5.4 and older don't have this command. Run the install command again, then restart the service.

On Linux:

```
systemctl --user restart anywhere
```

On macOS:

```
launchctl kickstart -k gui/$(id -u)/com.hexos.anywhere
```

## Sign in

1. Run:

```
anywhere login
```

2. Open the link the command prints in a browser, and sign in with your HexOS account. The browser can be on another device, such as your phone.
3. Return to the terminal. It prints your account and the name this machine has on it.
4. Choose the Anywhere license this machine should use. Press the Up and Down arrow keys to move through the list, and press Enter to choose.

The command starts a background service that keeps your addresses working. On Linux it is a systemd user service. On macOS it is a launch agent.

> **Warning:** On Linux, your addresses stop working when you log out of the machine, unless lingering is on for your user. `anywhere login` tells you when this applies. To keep them working, run `sudo loginctl enable-linger <your user name>`.
{.is-warning}

## Add an app

1. Run this with your app's local address and the name you want in its web address:

```
anywhere add 192.168.1.10:8096 --name jellyfin
```

2. The first time, the command asks how visitors sign in. Choose **PIN code** or **Password** with the arrow keys and press Enter.
3. Type the PIN code or password, then type it again. A PIN code has exactly 6 digits. A password has 8 to 128 characters.

The command prints the app's address, such as `https://jellyfin.k7pqm4tz.relay.hexos.com`. Your machine gets one certificate for all its Anywhere addresses, so the first app can take a few minutes to open.

Options for `anywhere add`:

| Option | What it does |
| --- | --- |
| `--name <name>` | Sets the first part of the app's web address. Only lowercase letters, numbers, and hyphens are allowed. |
| `--https` | Try HTTPS first. You rarely need this, because Anywhere finds out by itself whether the app answers over HTTP or HTTPS. |
| `--pin` | Gives this app a PIN code of its own. |
| `--password` | Gives this app a password of its own. |
| `--app-login` | Lets the app sign people in itself, with no PIN code or password page in front. Use it for apps with phone or TV apps that can't show a web page. |
| `--no-signin` | Opens the app to anyone with its address. Anywhere sets no limit on wrong sign-ins. |

To find apps you haven't added yet:

```
anywhere discover          # the Docker containers on this machine
anywhere discover --scan   # web pages on other machines on your network
```

Each row ends with the command that adds that app.

## Check that it works

```
anywhere list     # your apps, their addresses, their certificates and whether they answer
anywhere status   # your account, license, connection and version
anywhere doctor   # checks the service, the connection and each app's local address
```

`anywhere doctor` prints `ok` or `FAIL` for each check. A `FAIL` on an app means nothing answered at its local address.

## Commands

Your server:

```
anywhere license [<id>]      # shows your licenses, or puts one on this machine
anywhere license release     # takes the license off this machine, so another machine can use it
anywhere rename <name>       # changes this machine's name
anywhere logout              # takes every address down and signs this machine out
```

Apps:

```
anywhere edit <name> --name <new name>     # changes the app's web address
anywhere edit <name> --target <ip:port>    # changes the app's local address
anywhere remove <name>                     # takes the app's address down
anywhere signin                            # changes the PIN code or password for the whole machine
anywhere signin <name> --pin               # or --password, --default, --app, --off
```

Game servers:

```
anywhere games                    # shows your game servers
anywhere games catalog            # shows the games Anywhere knows
anywhere games found              # shows the game servers in Docker containers on this machine
anywhere games scan               # looks for game servers on your network
anywhere games add <game> <ip>    # --ports A,B sets local ports that differ from the game's usual ones
anywhere games edit <id>          # --host <ip>, --ports A,B
anywhere games remove <id>
```

Usage and limits:

```
anywhere usage [24h | 7d | 30d]        # each app's traffic, and the time spent at your speed limit
anywhere regions                       # shows the regions visitors can come from
anywhere regions US CA                 # lets visitors come only from these regions
anywhere regions --all                 # lets visitors come from every region
anywhere block <ip or range>           # blocks an address, or a range such as 198.51.100.0/24
anywhere unblock <ip or range>
```

Your own domain:

```
anywhere domain                   # shows your domain and its DNS record
anywhere domain set example.com
anywhere domain verify
anywhere domain remove
```

[Use your own domain with HexOS Anywhere](/features/remote-access/custom-domain) explains the DNS record.

## Where settings are kept

| System | Folder |
| --- | --- |
| Linux | `~/.config/anywhere` |
| macOS | `~/Library/Application Support/anywhere` |
| Linux, when run as root | `/var/lib/anywhere` |

The folder holds this machine's sign-in and settings. `anywhere logout` deletes it.

## When something needs attention

- **A command says HexOS is taking too long to answer.** HexOS is busy. Wait a few minutes and run `anywhere list` to see whether the change was saved before you try again.
- **A command says it can't reach HexOS, on version 0.5.3 or older.** Those versions stop waiting after 30 seconds. To update, see [Update the anywhere command](#update-the-anywhere-command).
- **`anywhere add` says this machine has no Anywhere license.** Run `anywhere license` to see your licenses, then `anywhere license <id>` to put one on this machine.
- **An address stops working after you log out of the machine.** Turn on lingering for your user. See [Sign in](#sign-in).
- **`anywhere discover` says it can't read `/var/run/docker.sock`.** Your user can't see Docker's containers. Add the app by its address with `anywhere add <ip:port>`, or look on the network with `anywhere discover --scan`.
