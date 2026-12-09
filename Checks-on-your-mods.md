Magrathea checks your mods in two ways: when it downloads them, and every time a server starts.

## The tick: the file is the one that was published

Modrinth and CurseForge publish a checksum (a fingerprint) for every file. When Magrathea downloads a mod, it compares the file with that checksum, and keeps the file only if they match.

On the **Mods** tab, a green tick (✓) next to a mod means it passed that check. Hover over it to see which site's checksum it matched. The server jar gets one too, when Mojang or PaperMC publish a checksum for it.

No tick doesn't mean something is wrong. Some files have nothing to check against: Fabric's server jar, and some CurseForge files.

### "Changed since checked"

**Check for updates** reads every tracked jar again. If one isn't the file that passed the check any more, the Mods tab tags it **changed since checked**. If you replaced or rebuilt it yourself, that's fine.

The next update replaces a changed jar with the published one. That's the safe choice, so it's the default. If you changed it on purpose and want to keep it, tick **Keep my version** next to it. Updates then skip that mod, security fixes included, until you untick it. On the command line: `MCSfetch keep <server> <mod>`, and `--off` to undo it.

## The mod check: before every start

Before a server starts, the mod check reads every jar in its `mods` folder. It tells you if a mod is for a different Minecraft version, needs a newer Fabric Loader, or needs another mod you don't have.

### A missing mod

When a mod needs another mod you don't have, the mod check shows one or two buttons:

- **Install what it needs** asks the site the mod came from what it needs, and installs that. This works for mods from Modrinth. A server that's running has to be restarted before it uses them.
- **Search for ...** fills in the mod search for you, when the button above can't help (a mod no site knew, or one from a site Magrathea can't ask yet).

On the command line: `MCSfetch needs <server> <jar>`.

### A mod carried twice

Some mods carry other mods inside their own jar. Fabric API is dozens of small mods in one file, for example. If you also put one of those carried mods in the folder by itself, the server has two copies.

Usually that's fine: the loader keeps one copy and starts. But some pairs clash and hang the server while it starts. ViaVersion beside ViaFabric does: ViaFabric brings its own ViaVersion.

So the mod check warns about it, on the **Mods** tab, in the check before a start, and in the notices. If the server hangs while starting, remove the loose copy first: the mod that carries it brings its own.

### A server that hangs while starting

A start that hasn't finished in 5 minutes is stopped, and Magrathea doesn't try it again on its own. Before 0.10 it was tried again every 5 minutes, forever. The notices and the server's page say so, and **Show the last run** opens what the server printed before it was stopped. A crash after the server has started still restarts it, as before.

See also [Mods uploaded by hand](Mods-uploaded-by-hand).
