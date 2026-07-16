Found a bug? Here's some quick steps to try fix the issue. Still not working? Please tell us so we can fix for the next release!

## 🎯 Troubleshooting

Try these steps first before raising a bug report.

### 1️⃣ Check if Blaze Map is up to date

Most updates to Blaze Map contain some bug fixes. We might have already released a fix for your problem! If possible, also check if the server is using the latest version.

**Technical note:** Blaze Map follows semver, so moving to the latest release within a major version shouldn't have breaking changes. This is true for both user save files and for our addon API. When possible, _always_ try use the latest version to benefit from new features, bug fixes, and performance improvements. 

If something does break when upgrading within a major version (the first non-zero number is the same), then that's a bug [[we need to know about|Bugs-&-Troubleshooting#report-a-bug]]!


### 2️⃣ Check if Blaze Map addons are up to date

Mods that add additional functionality to Blaze Map, like [Cartography](https://www.curseforge.com/minecraft/mc-mods/cartography), also periodically release bug fixes. Make sure you're using the latest version of those as well to benefit from those fixes. If possible, also check if the server is using the latest version.

### 3️⃣ Check if Blaze Map _and_ all its addons are present on the server

If Blaze Map is on the server, but a Blaze Map addon you use, like [Cartography](https://www.curseforge.com/minecraft/mc-mods/cartography), is _not_ on the server, then that addon won't work. 

Either: 
- Make sure Blaze Map and _all_ of the addons you're using are on _both_ the client and server, or
- Remove Blaze Map and all of its addons from the server to force it to run client-side only.

**Technical explanation:** The reason this is a problem is because Blaze Map will process data either only on the client side or only on the server side, not both. It decides which side to work on by checking if Blaze Map exists on the server or not. 

However, this becomes a problem if you're using an addon on your client that doesn't exist on the server. Since Blaze Map only checks for its own existence, if Blaze Map is on the server but the addon is not, then the client doesn't process the addon data, and the server obviously doesn't process the missing addon's data, so nobody ends up actually processes the data at all!

## ⚠️ Known issues & mod conflicts

### 🐛 Buttons are always white, regardless of if toggled on or off

This is a known issue caused by a conflict between Blaze Map and [FancyMenu](https://www.curseforge.com/minecraft/mc-mods/fancymenu). Unfortunately, this is not something we can fix on our end. 

### 🐜 The map background isn't showing up when connecting to a server

This bug is usually because Blaze Map is enabled on the server, but other Blaze Map addons you're using (such as [Cartography](https://www.curseforge.com/minecraft/mc-mods/cartography)) are not. Either make sure that all relevant mods are on both the client and server, or remove Blaze Map from the server to force all processing to happen on the client side. 

This is a known problem with certain versions of the [HardRock TFC](https://www.curseforge.com/minecraft/modpacks/terrafirmacraft-hardrock) modpack where the server bundle was released with Blaze Map included but not Cartography. 

### 🪲 The map doesn't change when moving between server instances

Blaze Map currently saves its data per IP. So if you connect to a server that moves you between different "instances", such as for minigames, Blaze Map will still consider it the same world. 

This is a known problem that will hopefully be fixed in a future update.

### 🐞 My server moved to a new IP and I've lost all my maps

As above, Blaze Map stores its data for servers per IP. This means that if your server's IP changes, Blaze Map will no longer see your existing map tiles.

To fix this, you can manually move that map data from the old location to the new:

1. Go to `<path to Minecraft folder>\blazemap-servers\<old server IP>`
2. Copy all the contents from that folder
3. Go to `<path to Minecraft folder>\blazemap-servers\<new server IP>`
4. Paste what you just copied inside that folder
5. Reconnect to the server to confirm the maps are now showing

### 🦗 Weird lines showing up along chunk borders where there's grass, leaves, or water

This is a known issue with how we receive biome-related colour information from Minecraft. This is something we intend to fix in a future release, but unfortunately it's not a problem that's easy for us to solve. We've just got to live with it for now.

**An explanation for the curious:** For certain blocks, we fetch a colour value from Minecraft that's been tinted based on biome. This is why savannahs look brownish, jungles are bright green, while swamps have their darker, more muted tones. 

However, at the edge of your render distance, Minecraft doesn't know what biome the next chunk is in. Because of that, Minecraft tries to blend the blocks along that edge with the "default" biome colour variant. This happens even if the next chunk is still in the same biome. Because of this, that can leave these small lines of incorrectly blended blocks at the edge of your render distance.

### 🐧 I'm using Linux, and the map sometimes gets stuck when updating

Based on the reports we've received, this bug seems to be linked to running Minecraft off of an NTFS drive/partition, such as one you may be sharing with a Windows install. Try moving your Minecraft install to a non-NTFS drive, such as ext4, and that should solve the issue.

Generally speaking, while NTFS is _technically_ compatible with Linux, there's still a lot of issues with the integration. It is generally recommended not to run games on Linux via NTFS, at least at time of writing.

If you're experiencing this problem and you're _not_ running Minecraft on Linux from an NTFS drive, please [[report the bug to us|Bugs-&-Troubleshooting#report-a-bug]]!

### ⬆️ Blaze Map isn't available for the latest version of Minecraft

Yeah, we know. As most of our users come from the TerraFirmaCraft community, **we've been focusing on the Minecraft versions used by that mod: 1.18.2 and 1.20.1**. We hope to release versions of Blaze Map for newer versions of Minecraft at some point, but for the time being, we're focused on providing the best experience for the majority of our existing userbase.

If you want Blaze Map to be available for newer versions of Minecraft, please do bug us about it [in the Discord](https://lordfokas.dev/discord)! Showing a want for it to exist will let us know it's worth prioritising.

### 👕 Blaze Map isn't available for Fabric

As with the above, we've been focusing development resources on our current main userbase, the TerraFirmaCraft community. As that mod is (Neo)Forge only, we've been focusing our efforts on (Neo)Forge for the time being.

If you want Blaze Map to be available for Fabric/Quilt/something else, please do bug us about it [in the Discord](https://lordfokas.dev/discord)! Showing a want for it to exist will let us know it's worth prioritising.

## 📫 Report a Bug

Assuming you've already tried the troubleshooting steps above, here's how to tell us about your problem.

- The best way to contact us is via our Discord: https://lordfokas.dev/discord
- We also have a GitHub issue tracker: https://github.com/LordFokas/BlazeMap/issues 
  - Though it's still worth poking us on Discord after raising a GitHub issue to make sure we see it!

There's also an internal bug tracker used by us devs. Unfortunately, permissions issues with the software mean we can't share that publicly, but know that we are tracking more bugs and feature requests than what you can see!

### ✉️ What to send?

When raising a bug report, please try to include the following info we need to figure out what's going wrong:

- If possible, a screenshot or screen recording of the issue happening.
- What were you doing when the bug happened?
- Are you running Minecraft locally, using LAN, or connecting to a server?
- Show us the data from the Blaze Map debugging screen:
  - In the world experiencing the issue, run `/blazemap debug on`
  - Screenshot the data that shows up
  - Disable the debug screen with `/blazemap debug off`
- If you can't do the above (eg you're crashing before the world loads), instead send us the version numbers of the following:
  - Minecraft
  - Blaze Map
  - Any Blaze Map addons you're using (like Cartography)
- What other mods/modpack are you running?
- Please include the `latest.log` file, especially if an error message is given. This can be found at `<path to Minecraft folder>\logs\latest.log`

All this info should give us the best chance to replicate the problem ourselves and fix it!
