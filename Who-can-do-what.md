There are three levels of trust. Pick the lowest one that does the job.

## 1. Web helper

A web key only. No Linux login.

- Can use whatever the web page offers, and nothing else.
- Everyone with a key has the same access on the web page.

## 2. SSH helper

A Linux login in the `minecraft` group. No admin privileges on the operating system: they can't use `sudo` to run anything as root.

- Can run the everyday Magrathea commands (create, import, configure, fetch mods, back up, start and stop), always as the `minecraft` user.
- Can change or break anything the `minecraft` user owns: worlds, mods, and the backups kept on this machine.
- Can't change anything root owns: the Magrathea program, the keys file, the audit log, the systemd units, or the separate backup copy. They can read the keys file, but it only holds scrambled copies (hashes), not the keys.
- It's a full, ordinary account on the machine, not just a way into the servers: they can sign in at the login screen or by remote desktop like any other user.

## 3. Operator

`sudo` and root, the admin privileges on the operating system: the person who runs the machine. This is not the same as op in Minecraft, although that's powerful in its own right.

- Makes and revokes web keys.
- Sets up the separate backup copy with `sudo MCSoffbox set <folder>`.
- Owns the machine, and can do anything on it.

A key belongs to whoever holds it. If someone shares their key, the audit log can't tell who used it, so give each person their own and revoke the ones that aren't needed any more.

See [Setting up a helper](Setting-up-a-helper) for how to add and remove each kind.