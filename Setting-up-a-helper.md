A helper is someone you trust to help run your servers. There are two kinds, and [Who can do what](Who-can-do-what) explains the difference. Only you, the operator, can set either one up, because both need `sudo` (Admin).

## A web helper (a web key only)

On the server, make them a key:

```
sudo MCSkey add <their name>
```

This prints their key **once**. Only a scrambled copy (a hash) is kept, so it cannot be shown again. Give it to them privately.

For now, a web helper uses the page at the server itself, or through a tunnel you open for them: see [Reaching the web page from another computer](Reaching-the-web-page-from-another-computer). Proper remote access comes later, with HTTPS.

To take their access away:

```
sudo MCSkey revoke <their name>
```

This ends their sessions at once. `sudo MCSkey list` shows who has a key, and `sudo MCSkey audit` shows who did what.

## An SSH helper (a Linux login)

1. Make them an account. It asks you to set a password for them. It does **not** give them `sudo`.

   ```
   sudo adduser <name>
   ```

2. Add them to the `minecraft` group. This is what lets them work on the servers. They need to log out and back in before it applies.

   ```
   sudo usermod -aG minecraft <name>
   ```

   (`-aG` adds the group and keeps the groups they already have.)

What they can do today:

- Change anything the `minecraft` user owns: server files, worlds, mods, and the backups kept on this machine.
- Send a command to a server's console: `echo "say hello" > /run/MCS@<server>.stdin`
- See how a server is doing: `systemctl status MCS@<server>`

What they can't do today: start or stop servers, run the `MCS` commands, read the console log, make or revoke keys, or touch the separate backup copy.

**Never give a helper Admin privileges on the operating system (`sudo`).** Anyone with `sudo` can do anything on the machine. ( This is not the same as OP privileges in Minecraft, although those are powerful in their own right.)

To remove them:

```
sudo gpasswd -d <name> minecraft
sudo deluser --remove-home <name>
```

The first line takes them out of the `minecraft` group. The second deletes their account and their home folder. If they also have a web key, revoke it too.
