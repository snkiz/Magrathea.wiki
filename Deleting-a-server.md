Deleting a server is done on the server computer, with one command. The web page has no delete button on purpose: a world is hard to rebuild, and a button is easy to press by mistake.

## Deleting it

```
MCSdelete <server>
```

It lists what will go and how much space that frees, then asks you to type the server's name. Press Enter without typing it, and nothing happens.

Once you've typed it, Magrathea:

1. Stops the server. Players aren't warned, so tell them in game first.
2. Takes one final backup and checks it by reading it back.
3. Deletes the server's folder and its older backups, to free the space.

If the final backup fails, nothing is deleted. The server stays stopped, and it says so.

It asks for your password, because it runs as the `minecraft` user. That also means an SSH helper can't use it.

## Before it will start

`MCSdelete` refuses a server that:

- **starts at boot.** Switch that off first: `sudo systemctl disable MCS@<server>`
- **has remote control allowed.** Switch that off first: `sudo MCSrcon disable <server>` (see [RCON and remote control](RCON-and-remote-control))

It tells you which one, and the command to fix it.

## The final backup

The final backup is kept in its own folder:

```
/opt/minecraft/backups/deleted/<server>-<date>-<time>/
```

It's kept apart from the daily backups, so the backup schedule never clears it out. A new server with the same name starts fresh, with no backups.

To see what deleted servers left behind:

```
MCSdelete backups
```

The home page lists them too, in a **Deleted servers** card. It only shows up when there is something in it.

## Putting it back

Changed your mind? Press **Restore** on the Deleted servers card, or on the server computer:

```
MCSdelete restore <folder>
```

The server comes back under its old name, as it was when it was deleted. It comes back stopped, and start at boot stays off; switch that on again yourself if you want it. The final backup stays in the list until you delete it.

It refuses if a server with that name exists now, or if something else uses its game port. It checks the backup the same way a normal restore does.

## Deleting the final backup for good

When you're sure you won't want that world back:

```
MCSdelete backups <folder>
```

Use the folder name from the list above. It asks you to type that name to confirm. There's no undo after this.

Your [separate backup](Keeping-a-separate-backup) is never touched. Copies of this server there stay until you clear them yourself, as root.
