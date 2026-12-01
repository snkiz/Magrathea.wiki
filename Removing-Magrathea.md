Removing Magrathea comes in two strengths. The gentle one keeps your worlds. The full one, `--purge`, deletes them too.

Run it as your normal user, from the Magrathea folder you installed from. It asks for your password when it needs it. If you deleted that folder, use the copy in the program folder: `/opt/mcs/MCSuninstall`.

## Look first

```
./MCSuninstall --dry-run
```

This lists everything it would remove, and changes nothing. Start here.

## Remove Magrathea, keep your worlds

```
./MCSuninstall
```

This removes the program, the services, and the `MCS` commands. It **keeps** your servers, worlds and backups, your settings and web keys, and the `minecraft` user. You type `uninstall` to confirm.

If you run the installer (`./MCSuser`) again later, everything is where you left it.

### Why the `minecraft` user stays

Your kept files belong to the `minecraft` user. Linux doesn't store a user's name on a file, only their number. If the user is deleted, the files belong to a bare number, and the next system user made on this machine can get that number, and your worlds with it. So the user stays as long as its files do.

See [Linux permissions in plain words](Linux-permissions-in-plain-words) for more on owners.

## Remove everything

```
./MCSuninstall --purge
```

This also **deletes** your servers, worlds, backups, settings, web keys, and the `minecraft` user.

Before it deletes anything, it offers to make a final, checked backup of each server into a `magrathea-final-<date>` folder in your own home folder. Those copies belong to you, and a `README.txt` beside them explains how to unpack one and run it without Magrathea.

Only the servers as they are now are saved, not the older backups. If you want those too, copy `/opt/minecraft/backups` somewhere safe first.

To confirm, you type the data folder's path (`/opt/minecraft`).

## Good to know

- **Both stop every server first, with no countdown.** Warn your players in game.
- **If anything still runs as `minecraft`** (a terminal you left open, say), or a final backup fails, nothing is removed. It tells you what's in the way.
- **Once removing starts, there's no undo.** If it stops halfway, run it again to finish the job.
- **Your [separate backup](Keeping-a-separate-backup) is never touched**, either way.
