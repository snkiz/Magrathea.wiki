The web page only listens on the server itself, and it has no HTTPS yet. So if your server is a separate machine (no screen, or in another room), the way to use Magrathea today is through a **tunnel**: a private, encrypted pipe from your own computer to the server. The browser on your computer talks to its own end of the tunnel, and the tunnel carries it across to the web page.

SSH can do this, and it's built into Linux, macOS and Windows. It's the recommended way, because one connection gives you both the web page and a command line on the server for the `MCS` commands.

The web page's port is `8080`, unless you changed it. Swap in yours below if so.

## The recommended way: SSH

On your own computer, open a terminal (on Windows, PowerShell) and run:

```
ssh -L 8080:127.0.0.1:8080 <you>@<server's local IP>
```

`-L 8080:127.0.0.1:8080` means: port 8080 on **this** computer leads to port 8080 on the server itself.

It asks for your password, and then you're logged in to the server, as usual. That window is now two things at once:

- **A command line on the server.** Run `MCShelp`, `MCSdelete`, `sudo MCSkey add`, and the rest, right there.
- **The tunnel.** While it's open, open <http://127.0.0.1:8080> in your browser and paste your web key.

Type `127.0.0.1`, not `localhost`. Both mean "this computer", but a browser may try `localhost` the newer way (IPv6) first, and many tunnels only answer the older way (IPv4), so `localhost` can fail where `127.0.0.1` works.

Typing `exit` (or closing the window) ends both, and the page stops working on your computer.

### The page only

If you only want the page, add `-N`:

```
ssh -N -L 8080:127.0.0.1:8080 <you>@<server's local IP>
```

`-N` means: don't open a command line, just hold the tunnel.

The window will look stuck, with no prompt. That's normal: it's holding the tunnel open. Leave it open while you use the page, and close it (or press Ctrl+C) to end the tunnel.

### Other tools

Remote desktop tools such as RustDesk have tunnels built in too, and they work the same way: one end on the server, at `127.0.0.1` port `8080`, and the other end on the computer you'll use.

If this computer already uses port 8080 for something else, pick another number for the first part: `-L 8081:127.0.0.1:8080`, then open <http://127.0.0.1:8081>.

The server's local IP is the one from [Router settings](Router-settings-the-basics), step 1.

## For a web helper

A web helper doesn't need a login on the server. Open the tunnel yourself, on a computer they can use, and they sign in with their own web key. Use the page-only command (with `-N`) for this: without it, the window left open on their computer is a command line logged in as **you**. See [Setting up a helper](Setting-up-a-helper).

## Caution tape: whoever reaches the tunnel reaches the page

The tunnel's end is a door to the web page. Anyone who can reach that door gets the sign-in screen, and with any valid key, the whole page. So only open it as far as you mean to:

- **Just this computer** is the safe choice, and what the SSH commands above do: only this computer can use its end.
- **The rest of your home network.** Most tunnel tools can share their end with other computers. Remember that the page has no HTTPS: between the computer with the tunnel and the others, keys and everything on the page travel unencrypted, so anyone on the same Wi-Fi could read them. Think twice.
- **The internet: don't.** Not from the server, not from your laptop, not through your router. Without HTTPS, everything is readable along the way, and anyone in the world can try keys. Proper instructions for putting the page on the internet safely are coming. Until then, leave it at home.

Keys still matter either way: give each person their own, and revoke the ones that aren't needed (see [Who can do what](Who-can-do-what)).
