Every file and folder on Linux has three sets of permissions:

- **Owner**: one user.
- **Group**: everyone in one group.
- **Others**: everyone else.

Each set can **read** (r), **write** (w) and **execute** (x). For a folder, "execute" means you can go into it.

## Reading `ls -l`

```
ls -l /etc/opt/magrathea
```

shows a line like this one:

```
-rw-r----- 1 root minecraft 812 Nov 26 14:03 keys.json
```

- `-rw-r-----` is the permissions: the first `-` means it's a file (`d` would be a folder). Then three letters each for the owner (`rw-`: read and write), the group (`r--`: read only) and others (`---`: nothing).
- `root` is the owner. `minecraft` is the group.

So root can change the keys file, the `minecraft` group can only read it, and nobody else can even look.

## Why the `minecraft` user owns the servers

Every server runs as the `minecraft` user, and a server has to write its own world. Running them as a separate user also keeps them away from your own files.

Mods and plugins run as that user too, and so does the web page. Anything the `minecraft` user can do, a mod can do.

## Why some things belong to root

Root is the machine's administrator. `sudo` runs a command as root, so it means admin privileges on the operating system. This is not the same as op in Minecraft, although that's powerful in its own right.

- **The program** (`/opt/magrathea`): so a mod cannot rewrite the web page or the tools.
- **The keys file** (`/etc/opt/magrathea/keys.json`): so nothing running as `minecraft` can add a key. The `minecraft` group can read it, because the web page needs to check keys, but it only holds hashes, never the keys themselves.
- **The audit log**: kept in the system journal, which the `minecraft` user cannot change. Read it with `sudo MCSkey audit`.
- **The separate backup copy**: so a helper or a mod cannot delete it. See [Keeping a separate backup](Keeping-a-separate-backup).

## What the `minecraft` group means

A member of the `minecraft` group can act as the server: read and change everything the `minecraft` user owns. That's why adding someone to it is a big step.

To see someone's groups:

```
id <name>
```

## Your own files in `/opt/minecraft`

You don't have to be the `minecraft` user to work on a server's files. Once you're in the `minecraft` group (log out and back in after installing), you can add and edit files in `/opt/minecraft` yourself. They're owned by you until the next time the installer runs, and the server reads and writes them through the group.

Two settings on every folder in there make that work:

- **The group sticks** (the setgid bit, the `s` in `drwxrws---`): anything new made in a folder gets the folder's group, `minecraft`, not yours.
- **New files are group read/write** (a default ACL, from the `acl` package): whatever your own settings would have given it.

### The gotcha: `cp` gets these settings, `mv` does not

Both settings only apply when a file is **created** in the folder. A copy (`cp`), a download, or saving from an editor makes a new file, so it comes out right.

A move (`mv`) within the same disk doesn't create anything: it only renames the file. The file keeps the owner, group and permissions it already had, so it can end up in your own group, and unreadable to the server. Unpacking an archive with "keep permissions" (`tar -p`, or any tar run as root) does the same.

So **copy files in, don't move them**. If a server complains it can't read something, check it with `ls -l`: the group should be `minecraft`, with `rw` for the group. Running `./MCSuser` again from the Magrathea folder fixes everything in `/opt/minecraft`: it makes the `minecraft` user the owner of every file there, with the right group and permissions.
