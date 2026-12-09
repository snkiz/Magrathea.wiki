When a new version of Magrathea is out, the web page shows a notice:

> Magrathea 0.10 is out (you have 0.9). Nothing has been changed: updating is up to you.

The **Release notes** button opens the release's page on GitHub, so you can read what changed before you decide.

## What it does, and doesn't do

- Once a day, the server asks GitHub for the list of Magrathea releases.
- It sends no login and nothing about your servers. GitHub sees your house's public IP and the version of Magrathea you have, like any web page you visit would.
- It **never** downloads or installs anything. Updating is always a step you take yourself.
- If the server is offline, or GitHub doesn't answer, you just don't see a notice. Nothing breaks.

Test versions (pre-releases) only show up if you're already running a test version. On a normal release, you only hear about normal releases.

## Hiding the notice

Press **Got it** on the notice. That hides it in this browser until the next version comes out. **Settings** has a button to show hidden notices again.

## Turning it off

Open **Settings** (top of the page) and untick **Tell me when a new Magrathea is out**.

That stops the daily question to GitHub altogether. The setting is saved on the server, so it's off for everyone who uses the page.

## Updating

The [install guide](https://github.com/snkiz/Magrathea/blob/main/INSTALL.md#updating) has the steps. In short: get the new files, then run `./MCSuser` again, or install the newer .deb the same way you installed the first one. Your servers and backups are left alone.
