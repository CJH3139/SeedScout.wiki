# FAQ

**The map says "Enter a seed above".**
You are on a server. Type the seed and click **Apply**.

**The map does not match the world.**
Check that the seed is correct. On servers, custom world generation and data packs are not visible to the client, so the map assumes vanilla. See [Accuracy and Limitations](Accuracy-and-Limitations).

**The map says "Unsupported world".**
SeedScout could not build world generation for this world, for example because of a world type or mod it does not support. The game log has details.

**Results are far away, but I know something is closer.**
The search starts from the map center. Click **Center** first.

**Teleport does nothing.**
You need permission to use commands, and you must be in the same dimension as the target.

**The tile cache uses too much space.**
Delete the `seedscout/tiles` folder, or set `diskCache` to `false` in `config/seedscout.json`.

**Can I change the key?**
Yes, under Options > Controls > Key Binds > SeedScout.

**Does the server need the mod?**
No. SeedScout is client side only.

**Is it allowed on my server?**
Some servers ban seed map tools. Check the server's rules.

**Where do I report bugs?**
Open an issue at https://github.com/CJH3139/SeedScout/issues. Include your Minecraft version, SeedScout version, and the seed if you can.
