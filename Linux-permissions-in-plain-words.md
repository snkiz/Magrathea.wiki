Every file and folder on Linux has three sets of permissions:

- **Owner**: one user.
- **Group**: everyone in one group.
- **Others**: everyone else.

Each set can **read** (r), **write** (w) and **execute** (x). For a folder, "execute" means you can go into it.

## Reading `ls -l`

```
ls -l /etc/MCS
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

- **The program** (`/opt/mcs`): so a mod cannot rewrite the web page or the tools.
- **The keys file** (`/etc/MCS/keys.json`): so nothing running as `minecraft` can add a key. The `minecraft` group can read it, because the web page needs to check keys, but it only holds hashes, never the keys themselves.
- **The audit log**: kept in the system journal, which the `minecraft` user cannot change. Read it with `sudo MCSkey audit`.
- **The separate backup copy**: so a helper or a mod cannot delete it. See [Keeping a separate backup](Keeping-a-separate-backup).

## What the `minecraft` group means

A member of the `minecraft` group can act as the server: read and change everything the `minecraft` user owns. That's why adding someone to it is a big step.

To see someone's groups:

```
id <name>
```
