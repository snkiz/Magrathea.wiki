To run a Minecraft server you have to accept Mojang's End User License Agreement (the EULA). Magrathea asks once, when you make your first server, on the web page or with `MCScreate`. Nothing is set without your yes, and that one yes covers every server on this machine.

## When Mojang changes it

Mojang sometimes changes the EULA. Magrathea keeps a fingerprint of the text you agreed to, and at most once a day it reads the EULA page on minecraft.net to see if the text is still the same. It looks when the web page is in use, or when you make a server.

If the text has changed:

- **Your servers keep running as they are.** Nothing about them is touched.
- The web page shows a notice, with a link to the new text.
- The next time you make a server, you're asked to accept the new text.

If minecraft.net can't be reached, nothing changes. It tries again later.

## What it sends

One request for the EULA page, with no login and no cookies. Mojang sees your house's public IP and the version of Magrathea you have, like any web page you visit would. Nothing about your servers or players is sent.

## Settings

Both are in **Settings** on the web page, and apply to everyone who uses the page.

- **Tell me when Mojang changes the Minecraft EULA**: on by default. Untick it to stop the daily check. You won't be asked again when the EULA changes.
- **Also tell players in game when the EULA changes**: off by default. When it's on, each running server gets one message, seen by everyone on it, not just operators.
