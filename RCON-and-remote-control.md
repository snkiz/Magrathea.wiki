## What it is

Minecraft has two ways to be controlled over the network:

- **RCON**: sends console commands from another program.
- **The management server** (Minecraft 1.21.9 and newer): can op and kick players and stop the server.

## Why it's off

- RCON sends its password and commands **unencrypted**.
- Anyone who gets the password or secret has control of the server, and it keeps working after their web key is revoked.
- What's sent through it isn't in Magrathea's audit log.

So both are off unless you, the operator, allow them for a server. The web page can't turn them on or show their passwords. Every time a server starts, Magrathea switches off anything you haven't allowed.

This can't stop a mod, though: a mod is a program and can open its own network port.

## Turning it on

```
sudo MCSrcon enable <server>
sudo systemctl restart MCS@<server>
sudo MCSrcon show <server>
```

The first line allows RCON for that server and shows a warning. The second restarts the server so it takes effect, which also makes a password. The third shows the port and password to connect with.

For the management server, add `management` to the first line: `sudo MCSrcon enable <server> management`. Magrathea doesn't set that one up: fill in the `management-server-*` lines in `server.properties` yourself.

The password sits in `server.properties`, which everyone in the `minecraft` group can read.

**Never open its port to the internet.**

## Turning it off

```
sudo MCSrcon disable <server>
sudo systemctl restart MCS@<server>
```

`MCSrcon list` shows which servers have it allowed.
