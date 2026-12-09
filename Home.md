# Welcome to the Magrathea wiki!

Magrathea runs Minecraft servers on a Linux machine and gives you a web page, and some commands, to manage them. This wiki explains how it works and why, written for anyone sitting at a terminal for the first time: a parent setting it up, or a player running their own server. Learning how Linux, permissions and servers work is half the point.

New here? Start with the [install guide](https://github.com/snkiz/Magrathea/blob/main/INSTALL.md). Is your server a separate machine? Use it [through a tunnel](Reaching-the-web-page-from-another-computer).

The folders named in this wiki (`/opt/minecraft`, `/opt/magrathea`, `/etc/opt/magrathea`) are the defaults. Before 0.10 the program was in `/opt/mcs` and the settings in `/etc/MCS`; updating moves them. A package from your Linux distribution may use other folders: `lib/MCS/paths.conf` in the program folder lists them.

## Who can do what

- [Who can do what](Who-can-do-what): the three levels of trust.
- [Setting up a helper](Setting-up-a-helper): adding and removing someone who helps run your servers.
- [Linux permissions in plain words](Linux-permissions-in-plain-words): what `ls -l` shows, and why some files belong to root.
- [Reaching the web page from another computer](Reaching-the-web-page-from-another-computer): the way to use a server with no screen, or in another room, through an SSH tunnel.

## Keeping your worlds safe

- [Keeping a separate backup](Keeping-a-separate-backup): a copy of your backups that helpers and mods can't delete.
- [RCON and remote control](RCON-and-remote-control): what it is, and why it's off.

## Running your servers

- [Router settings](Router-settings-the-basics): letting friends outside your house join.
- [Mods uploaded by hand](Mods-uploaded-by-hand): how Magrathea tracks mods you added yourself.
- [Checks on your mods](Checks-on-your-mods): what the tick means, installing a missing mod, a mod carried twice, and a server that hangs while starting.
- [The Minecraft EULA](The-Minecraft-EULA): why you agree once, and what happens when Mojang changes it.
- [Deleting a server](Deleting-a-server): removing one server, the final backup it leaves, and putting it back.
- [Removing Magrathea](Removing-Magrathea): uninstalling, with or without your worlds.
- [New release notice](New-release-notice): what the update notice is, and how to turn it off.

## Something wrong?

Report a bug on the [issues page](https://github.com/snkiz/Magrathea/issues). For a security problem, follow [SECURITY.md](https://github.com/snkiz/Magrathea/blob/main/SECURITY.md) and report it privately.

