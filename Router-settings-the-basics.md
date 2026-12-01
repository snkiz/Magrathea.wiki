# Letting friends in

Friends in your house can already join. Friends outside your house can't, until you tell your router to let them through to your server. This is called **port forwarding**. It sounds scary, but it's a form you fill in once.

You'll need three things: your server's address inside the house, your router's page, and your house's address on the internet.

## 1. Find your server's address inside the house

Every device in your house gets its own address from the router, called its **local IP**. It looks like `192.168.1.50`. On the server, run:

```
hostname -I
```

This prints the server's addresses. The first one, usually starting with `192.168.` or `10.`, is the one you want. Write it down.

## 2. Open your router's page

Your router has its own web page. To find its address, run this on the server:

```
ip route
```

Look at the line that starts with `default via`. The address after it, often `192.168.0.1` or `192.168.1.1`, is your router. Type it into a web browser on any computer in the house.

It will ask for a password. If you never changed it, it's usually printed on a sticker on the router itself.

## 3. Give your server an address that doesn't change

The router can hand your server a different local IP after a restart, and then the forward points at nothing. Most routers let you reserve one. Look for something like **DHCP reservation**, **Address reservation** or **Static IP**, pick your server from the list, and keep the address you wrote down.

## 4. Forward the game port

Look for **Port forwarding**. Every router hides it somewhere different: try **Advanced**, **NAT**, **Gaming** or **Virtual server**. Add a new rule:

- **Name:** anything, like `Minecraft`.
- **Port** (sometimes "external" and "internal" port): your server's port. The default is `25565`. Each server has its own, so add one rule per server you want friends to reach.
- **Protocol:** TCP.
- **Device or IP:** your server's local IP from step 1.

Save it.

## 5. Tell your friends where to find you

Your house has one address on the internet, called its **public IP**. On any computer in the house, search the web for "what is my IP". Friends join with that address and the port, like `203.0.113.7:25565`.

Your public IP can change from time to time. If friends suddenly can't connect, check it again.

If it changes often, look up **dynamic DNS** (or DDNS): a free service that gives you a name that follows your public IP, so friends don't need the new number. Many routers have a setting for it.

If it still doesn't work, your internet provider may not allow forwarding on your plan. Ask them.

## Good to know

- **The whitelist keeps strangers out.** It's on by default, so only players you've added can join, even though the port is open.
- **A custom port isn't protection.** Using a port other than `25565` cuts down the noise from scanners that hunt for Minecraft servers, but it doesn't keep anyone out. The whitelist does that.
- **Never forward the web page.** It has no HTTPS yet, and it only listens on the server itself. Leave it that way.
