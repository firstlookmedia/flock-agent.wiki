# Collaboration

Flock has an open Keybase team that we use as a chatroom. Everyone is welcome, including developers, designers, UX people, or Flock users and administrators.

To use Keybase, you need to download the [Keybase app](https://keybase.io/) (it's open source), make an account, and join [this team](https://keybase.io/team/firstlookmedia.flock). Within the app, go to Teams, click "Join a Team", and type "firstlookmedia.flock".

# Development environment

See [BUILD.md](https://github.com/firstlookmedia/flock-agent/blob/master/BUILD.md) to set up your development environment.

# How Flock Agent works

Flock is a bird metaphor: You can think of an organization as a flock of birds, and each bird goes around collecting twigs and brings them back to the [central server](https://github.com/firstlookmedia/flock), er that is, the nest.

A "twig" is a piece of information that Flock Agent collects, and its defined by an [osquery]([osqueryd](https://osquery.io/)) SQL query. For example, the query for the "Operating system version" twig is `select * from os_version`, and it's set to run once every 24 hours. Users opt-in to enabling twigs -- while most users should enable all twigs, maybe someone really doesn't want their employer to know that they have Fortnite installed, so they can choose to not opt-in to the "Installed applications" twig. All of the twigs included in Flock Agent are defined in [flock_agent/twigs.py](https://github.com/firstlookmedia/flock-agent/blob/master/flock_agent/twigs.py).

The actual software uses a few components:

**osqueryd:** The osquery daemon runs as root and runs the SQL queries for each enabled twig and its defined intervals. It stores these in a the osquery results file.

**daemon:** The Flock Agent daemon runs as root. On a regular basis it monitors the osquery results file, and also a separate Flock logs file, for new data. When it finds it, it submits to the server. It also includes a simple API that the GUI uses to configure Flock -- like enabling and disabling twigs.

**GUI**: The GUI can always be accessed using a system tray icon. It includes an onboarding wizard for new users, it lets them enable and disable the remote server, and enable and disable specific twigs. For each twig they can also view the exact data that get sent to the server. The macOS version of the GUI also includes a health check, to help the user ensure their computer is configured securely, and it also helps users promptly install [Homebrew](https://brew.sh/) updates.

The GUI communicates to the daemon using a unix socket file. So for example, if a user enables a twig, the GUI will tell the daemon to enable the twig. The daemon will then update its twig settings and rewrites the osqueryd config file to include this new twig, and finally restart the osqueryd service.

# Tips for developing Flock Agent

If your development computer itself is already running Flock Agent, it might be tricky to develop it.

## How to totally stop Flock Agent on your computer

If the GUI is open, go to the Settings tab and click "Quit Flock Agent". Then quit the daemon:

- In macOS: `sudo launchctl unload /Library/LaunchDaemons/media.firstlook.flock-agentd.plist`
- In Linux: `sudo systemctl stop flock-agent`

If you're done developing and you want to start it again:

- In macOS: `sudo launchctl load /Library/LaunchDaemons/media.firstlook.flock-agentd.plist`
- In Linux: `sudo systemctl restart flock-agent`

And open the Flock GUI app.

## How to run a daemon and GUI from the source tree

In a terminal, go to the `flock-agent` directory, and then (once you're sure Flock Agent is totally closed) start the daemon:

- In macOS: `pipenv run sudo ./flock-agent -v --daemon`
- In Linux: `sudo ./flock-agent -v --daemon`

Then open a new tab and start the GUI:

- In macOS: `pipenv run ./flock-agent -v`
- In Linux: `./flock-agent -v`

## Important files to be aware of

If you want to test the onboarding screen, then the GUI settings file must have `first_run` set to `true` when you run the GUI. You can either edit the GUI settings file, or just delete it and the GUI will recreate it on first run.

If you want your computer to normally be submitting twigs to your production server, but when you're developing it you want to submit twigs to a local development server instead, the relevant information is in the daemon settings file. Before switching to the development server, you may want to make a backup of your daemon settings file, and then restore it when you're done developing.

In macOS, here are the relevant files:

- `/Applications/Flock.app/Contents/MacOS/flock-agent`: the Flock Agent binary
- `/Library/LaunchAgents/com.facebook.osqueryd.plist`: the launchd plist file for osquery
- `/Library/LaunchDaemons/media.firstlook.flock-agentd.plist`: the launchd plist file for the deamon
- `~/Library/LaunchAgents/media.firstlook.flock-agent.plist`: the launchd plist file for the GUI
- `~/Library/Application\ Support/FlockAgent/settings.json`: the GUI settings file (including `first_run`)
- `/usr/local/etc/flock-agent/global_settings.json`: the daemon settings file (including which twigs are enabled)
- `/usr/local/var/lib/flock-agent/socket`: the unix socket file that the GUI uses to communicate with the daemon
- `/usr/local/var/lib/flock-agent/flock.log`: file that temporarily holds Flock logs before getting sent to the server
- `/usr/local/var/lib/flock-agent/osquery.conf`: the osquery config file, which the daemon routinely rewrites
- `/usr/local/var/lib/flock-agent/osquery_logs/osqueryd.results.log`: file that temporarily holds osquery results before getting sent to the server
- `/usr/local/var/log/flock-agent/log`: the daemon log

In Linux, here are the relevant files:

- `/usr/bin/flock-agent`: the Flock Agent binary
- `/etc/systemd/system/flock-agent.service`: the systemd service for the daemon
- `~/.config/autostart/media.firstlook.flock-agent.desktop`: the desktop file for auto-starting the GUI
- `~/.config/FlockAgent/settings.json`: the GUI settings file (including `first_run`)
- `/etc/flock-agent/global_settings.json`: the daemon settings file (including which twigs are enabled)
- `/var/lib/flock-agent/socket`: the unix socket file that the GUI uses to communicate with the daemon
- `/var/lib/flock-agent/flock.log`: file that temporarily holds Flock logs before getting sent to the server
- `/var/lib/flock-agent/osquery.conf`: the osquery config file, which the daemon routinely rewrites
- `/var/lib/flock-agent/osquery_logs/osqueryd.results.log`: file that temporarily holds osquery results before getting sent to the server
- `/var/log/flock-agent/log`: the daemon log
