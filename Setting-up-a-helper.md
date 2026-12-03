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

1. Make them an account. It asks you to set a password for them. It does **not** make them an admin: they can't use `sudo` to run anything as root.

   ```
   sudo adduser <name>
   ```

2. Add them to the `minecraft` group. This is what lets them work on the servers. They need to log out and back in before it applies.

   ```
   sudo usermod -aG minecraft <name>
   ```

   (`-aG` adds the group and keeps the groups they already have.)

### It's a whole account, not just server access

`adduser` makes a full, ordinary Linux account. It is not the `minecraft` user: they sign in as themselves and keep their own files. The `minecraft` group adds the server access on top; apart from that, the account is the same as any other non-admin user's.

- They can sign in at the machine's own login screen, not only over SSH. The first time they do, their home folder fills with the usual desktop folders.
- If the machine has a remote desktop (RDP, VNC, RustDesk or similar), they can sign in through that too.
- On a shared or family PC, they're one more person with their own desktop on it. They can see whatever any user on that machine can see: shared folders, and other programs' files that aren't kept private.

So treat making an SSH helper as giving someone their own account on your computer. Give them a strong password, or better, an SSH key. If a whole account is more than you want to hand out, a web key (above) may fit better.

What they can do with the servers:

- Run the everyday Magrathea commands: `MCScreate`, `MCSimport`, `MCSconf`, `MCSfetch`, `MCSbackup`, `MCSstart` and `MCSstop`. They type them the usual way. `sudo` asks for **their own** password, and the command runs as the `minecraft` user, never as root. `sudo -l` shows them the list.
- Use `MCShelp` and `MCSbrowse` as themselves, with no password.
- Change anything the `minecraft` user owns: server files, worlds, mods, and the backups kept on this machine.
- Send a command to a server's console: `echo "say hello" > /run/MCS@<server>.stdin`
- See how a server is doing: `systemctl status MCS@<server>`

Everything they run through those commands, and anything they add (a jar, a config), runs as the `minecraft` user, the same as a mod. So a helper can start, stop, change or delete any server, and the backups kept on this machine. That is why the [separate backup copy](Keeping-a-separate-backup) matters. `MCSconf` opens files for them in a locked-down editor (nano in restricted mode) that can save only that file and can't run other commands.

What stays with you, the operator: deleting a server (`MCSdelete`), web keys (`MCSkey`), RCON (`MCSrcon`) and the separate backup copy (`MCSoffbox`). They also can't read the console log with `journalctl`. To let them see the console, give them a web key too.

**Never give a helper Admin privileges on the operating system (`sudo`).** Anyone with `sudo` can do anything on the machine. ( This is not the same as OP privileges in Minecraft, although those are powerful in their own right.)

To remove them:

```
sudo gpasswd -d <name> minecraft
sudo deluser --remove-home <name>
```

The first line takes them out of the `minecraft` group. The second deletes their account and their home folder. If they also have a web key, revoke it too.
