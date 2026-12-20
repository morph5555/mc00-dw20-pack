# MC00 · Direwolf20 1.21 client pack

Client pack for **MC00**, a small private Minecraft server: **FTB Direwolf20 1.21 (v1.25.0)** plus the four RFTools add-ons the server runs. Import it once, then join `mc00.grossmans.dev`.

## ⬇️ Download

**[mc00-lab-dw20-1.25.0.zip](https://github.com/morph5555/mc00-dw20-pack/releases/latest/download/mc00-lab-dw20-1.25.0.zip)** (about 42 MB) · [all releases](https://github.com/morph5555/mc00-dw20-pack/releases)

This is a normal CurseForge-format modpack file, not a program, so there's nothing to "run" and Windows won't warn about it. Your launcher reads it and downloads the ~320 mods directly from CurseForge. **Don't unzip it**; import the .zip as-is.

## What you need

- A Minecraft: Java Edition account
- About **10 GB of RAM** free for Minecraft (the pack sets 10 GB; 8 GB works if you are short)
- Roughly 3 GB of disk space
- **Your Minecraft name on the server whitelist.** Ask the server owner to add you before your first join.

## Option A: CurseForge app (recommended)

1. Install the **CurseForge** app from curseforge.com and pick **Minecraft**.
2. Click **Create Custom Profile**, then the **Import** link next to it.
3. Choose the `mc00-lab-dw20-1.25.0.zip` you downloaded.
4. Wait while it downloads the mods (several minutes on first install).
5. Click **Play**. The first launch takes a while.

## Option B: FTB App ✅ tested

Tested and confirmed working on 2026-12-19: imported, launched and joined the server.


1. Install the **FTB App** from feed-the-beast.com.
2. Go to **Library → Import** (or the **+** button), choose **Import from file** and pick the zip.
3. If a mod's author doesn't allow third-party downloads, the app lists it with a link. Download that file and drop it where the app shows.
4. Click **Play**.

## Option C: Prism Launcher

1. Install **Prism Launcher** from prismlauncher.org and sign in with your Microsoft account.
2. **Add Instance → Import**, pick the zip, then **OK**.
3. If Prism lists any "blocked mods", click each link, download the file to your Downloads folder, and Prism picks it up.
4. Right-click the instance → **Edit → Settings → Memory**, set max to **10240 MB**. Then **Launch**.

## Joining

The server is already in your **Multiplayer** list as **MC00**. If it isn't, use **Add Server** with:

```
mc00.grossmans.dev
```

## Troubleshooting

| Problem | Fix |
|---|---|
| "You are not white-listed on this server" | Send the server owner your exact Minecraft name. |
| "Mod rejections" / "mismatched mod list" | Delete the instance and re-import the **latest** zip from this page. Don't add or update mods yourself. |
| Game crashes or freezes on load | Give it more memory (10 GB). Close browsers and other games. |
| "Can't resolve hostname" / timeout | Check you typed `mc00.grossmans.dev`. If it was working before, the server may be restarting; try again in a few minutes. |
| A mod is "blocked" in FTB App or Prism | Use the link it gives you to download that one file manually, or use the CurseForge app instead. |

## Pack details

| | |
|---|---|
| Minecraft | 1.21.1 |
| Mod loader | NeoForge 21.1.268 |
| Base pack | FTB Direwolf20 1.21, v1.25.0 (pack release r2) |
| Extra mods | RFTools Builder, Storage, Control, Dimensions (CurseForge 347706, 350006, 250763, 240950) |
| Zip SHA-256 | `5c8858fc58f6b51226a953908cdadcf351edbdec8b9bf7277bde59d9689da9cf` |

## Credits

The Direwolf20 1.21 pack, its configs and scripts are the work of the **Feed The Beast** team. All mods belong to their authors and are downloaded from CurseForge by your launcher. This repository only exists so a few friends can join MC00, one private server; it is not affiliated with FTB, CurseForge or Mojang. If you are a rights holder and want something removed, open an issue and it will be taken down.
