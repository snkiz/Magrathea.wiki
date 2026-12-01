Mods you install through Magrathea's search are tracked: Magrathea knows where they came from and can check them for updates.

Mods you upload yourself on the **Files** tab (or copy into the server's `mods` folder, or `plugins` on a Paper server) are checked when you press **Check for updates**. Magrathea asks Modrinth whether it knows the file. It sends only a fingerprint of the file (a checksum), never the file itself.

- **If Modrinth knows it**, the mod is tracked from then on, like one you installed through search. The Mods tab shows it with an **uploaded** tag. Its file keeps the name you gave it.
- **If not**, it's listed under **Not tracked for updates** on the Mods tab, with the reason. A mod you built or changed yourself lands here. That's expected: it works fine, it just can't be checked for updates.

Nothing is moved, renamed or deleted, and nothing happens at upload time, only when you check for updates.

The mod check still reads every mod before a start, so you'll hear about a missing dependency or the wrong Minecraft version.

For mods that aren't tracked, check each mod's own page yourself and upload the new version by hand.
