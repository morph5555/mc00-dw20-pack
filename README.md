# MC00 · Direwolf20 1.21

Everything you need to join **MC00**, a small private Minecraft server. Set it up once, and after that your game updates itself.

**Already playing?** See the **[ore guide](ORES.md)** for where to dig in every dimension.

**Questions, or want to join us?** Come to our **[Discord server](https://discord.gg/T2N9mvdGve)**. Agree to the family rules when Discord asks, then someone will let you in. The server looks empty until then, and that's normal.

## Start here

You need a **Minecraft: Java Edition** account, and the server owner has to add your Minecraft name to the whitelist first. To ask, join our [Discord](https://discord.gg/T2N9mvdGve) and post your exact Minecraft name once you've been let in.

1. **Install the FTB App** from [feed-the-beast.com](https://www.feed-the-beast.com) and sign in with your Microsoft account.
2. **[Download the MC00 pack](https://github.com/morph5555/mc00-dw20-pack/releases/latest/download/mc00-lab-dw20-1.25.0.zip)** (about 57 MB). Don't unzip it.
3. In the FTB App, go to **Library → Import**, choose the file option and pick the zip. This takes a few minutes.
4. **Give the game enough memory.** Open the instance's **Settings**, find **RAM Allocation** and set it to **10 GB** (10240 MB). If your computer has 16 GB in total, use 8 GB. Don't skip this step, or the game may freeze when you join.
5. Click **Play**, then **Multiplayer**, and join **MC00**.
6. If it asks you to verify the server's **fingerprint**, copy this code, paste it in and click **Verify**. You only do this once.

   ```
   41361eb01d605d131240bdbe0cff1023e040c32a9d4ba73283549b76d3a86f60
   ```

7. The first time, it downloads the server's mods. Click the download button, let the game close, then click **Play** and join again.

The first join can take a few minutes. If Windows says "Not Responding", wait and don't click anything.

## Updating

**You don't have to do anything.** When the server changes, your game updates itself the next time you click **Play**.

### Already playing with an older pack?

You need to do this once. Pick one:

**Easiest: start fresh.** Follow **Start here** again with the new download. Your buildings and items are safe, because they're on the server. To keep your key bindings and map, copy `options.txt` and the `local` folder from your old instance to the new one. Delete the old instance only after the new one works.

**Or keep your current instance** (tested with the FTB App on December 26, 2026):

1. Close Minecraft.
2. Download [automodpack-mc1.21.1-neoforge-4.0.7.jar](https://github.com/Skidamek/AutoModpack/releases/download/v4.0.7/automodpack-mc1.21.1-neoforge-4.0.7.jar).
3. In the FTB App, right-click your instance, choose **Open Folder → Mods**, and put the file there.
4. Click **Play** and join MC00. When it asks for the server fingerprint, paste this:

   ```
   41361eb01d605d131240bdbe0cff1023e040c32a9d4ba73283549b76d3a86f60
   ```

5. Download, let the game close, then click **Play** and join again.

## If something goes wrong

| Problem | Try this |
|---|---|
| The game freezes or you're dropped while joining | Check that memory is set to 10 GB (step 4), then try again and leave the mouse and keyboard alone while it loads |
| "You are not white-listed on this server" | Send the server owner your exact Minecraft name |
| MC00 isn't in your server list | Choose **Add Server** and enter `mc00.grossmans.dev` |
| The fingerprint doesn't match | Copy it again from step 6. If it still doesn't match, stop and tell the server owner |
| "Mod rejections" or "mismatched mod list" | Close the game, click **Play** and join again. If it still fails, start fresh |
| "Can't resolve hostname" or a timeout | The server may be restarting. Try again in a few minutes |
| The FTB App says a mod is "blocked" | Use the link it gives you to download that one file |

## Good to know

- **The server can change the mods on your computer.** That's how updates work without you doing anything. Only use this pack if you know and trust the person who runs MC00.
- You need about 5 GB of free disk space.

## Other launchers

These should work too, but only the FTB App has been tested with this version.

- **CurseForge app:** choose **Create Custom Profile**, then **Import**, and pick the zip.
- **Prism Launcher:** choose **Add Instance → Import** and pick the zip.

Set the memory to 10 GB in either one.

## Pack details

| | |
|---|---|
| Minecraft | 1.21.1 |
| Mod loader | NeoForge 21.1.268 |
| Base pack | FTB Direwolf20 1.21, v1.25.0 (pack release r4) |
| Extra mods | RFTools Builder, Storage, Control and Dimensions, Powah Addon, Dank Storage, AutoModpack |
| Zip SHA-256 | `6835356487c1799f47b7757122db58a762244a992712f4fff4c16ce659f876e8` |

## Credits

The Direwolf20 1.21 pack, its configs and scripts are the work of the **Feed The Beast** team. Automatic updates use **AutoModpack** by Skidam (LGPL-3.0, [source](https://github.com/Skidamek/AutoModpack)). All mods belong to their authors. This page only exists so a few friends can join one private server. It is not affiliated with FTB, CurseForge or Mojang. If you are a rights holder and want something removed, open an issue and it will be taken down.
