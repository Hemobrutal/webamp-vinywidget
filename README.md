# Webamp for VinyDesk

**English** · [Español](README.es.md)

![Webamp running as a VinyDesk widget, with its default skin](preview.png)

[Webamp](https://github.com/captbaritone/webamp) as a widget for [VinyDesk](https://github.com/Hemobrutal): a classic music player on your desktop. It plays the music of a folder you choose, and it opens the `.wsz` skins you give it.

This repository is also an example. If you want to learn how a community widget for VinyDesk is made, or how to import one, everything here is small and open: a `manifest.json`, an `index.html` and the files it loads.

> **Unofficial adaptation.** Webamp is made by [Jordan Eldredge](https://github.com/captbaritone) and the [Webamp contributors](https://github.com/captbaritone/webamp/graphs/contributors). This repository only adds the glue that turns it into a VinyDesk widget. It is not made, endorsed or supported by the Webamp project. Please send problems with this widget here, not to Webamp.

## What is inside

| File | What it is |
| :--- | :--- |
| `manifest.json` | Says what the widget is and what it asks for. |
| `index.html` | The page of the widget: starts Webamp, gives it your music and your skins. |
| `webamp/webamp.butterchurn-bundle.min.mjs` | Webamp 2.3.1 with Milkdrop, exactly as it comes in the npm package [`webamp@2.3.1`](https://www.npmjs.com/package/webamp/v/2.3.1) (`built/webamp.butterchurn-bundle.min.mjs`). Not edited. |
| `webamp/LICENSE.txt` | The license of Webamp (MIT). |
| `licenses/` | The licenses of butterchurn and butterchurn-presets, the Milkdrop part (MIT). |
| `preview.png` | The picture VinyDesk shows in its Catalog. |
| `LICENSE.txt`, `NOTICE.txt` | Licenses: see [Licenses](#licenses). |
| `tools/pack.py` | Builds the `.vinywidget` from this folder. |

It includes **Milkdrop**, the music visualizer, through [butterchurn](https://github.com/jberg/butterchurn) and its presets. It starts closed, because it uses the processor while it draws: open it from Webamp's menu (the small button at the top left of the player) → **Milkdrop**. It opens to the right of the player.

The only skin included is the default one that comes inside Webamp.

## Install it in VinyDesk

### From the Release file

1. Download `webamp.vinywidget` from the [latest Release](https://github.com/Hemobrutal/webamp-vinywidget/releases/latest).
2. Open the VinyDesk Studio and go to **Catalog**.
3. Press **Add widget** → **Choose file**, and pick the file you downloaded. You can also drag the file onto the Studio.
4. The Studio shows what the widget takes and what it asks for (see [Permissions](#permissions)). Press **Install**.
5. Choose your music folder. It appears on your desktop.

### From a link

1. Open the VinyDesk Studio and go to **Catalog**.
2. Press **Add widget** and paste this link:

   ```
   https://github.com/Hemobrutal/webamp-vinywidget
   ```

3. Press **Install** (or Enter). The Studio downloads the latest Release, then asks you as above.

A widget installed from the link updates itself when a new Release comes out, unless you turn **Update by itself** off in its options, or the new version asks for a new permission.

## Add skins

Webamp opens the classic `.wsz` skins. There are thousands at the [Winamp Skin Museum](https://skins.webamp.org/) (check that you may use each one).

1. In the Studio, open the options of the widget (the ☰ button on its card) and press **Open data folder**.
2. Put your `.wsz` files in the `skins` folder there. The widget makes that folder the first time it opens.
3. In the Studio, on the widget's card, open ☰ and press **Reload**: the widget opens again and reads its folders, without losing its place or settings. Your skins are listed under **Skins** in Webamp's menu: the small button at the top left of the player. (A right click opens the menu of VinyDesk, not Webamp's.)

The skin you choose is the one it opens with next time. A skin you open with **Load Skin…** is copied to the `skins` folder too, so it stays in the list.

Skins are kept in the widget's data folder: an update of the widget never removes them.

## Permissions

When you install it, VinyDesk tells you what it asks for. You can say no to each.

| Permission | Why |
| :--- | :--- |
| **Read a music folder** (`files.folder`) | To play your songs. It only sees the folder you choose, and the folders inside it. You can change it later with **Choose folder** in the widget's menu. |
| **Keep playing in the background** (`background`) | So the music does not stop when a game or a maximized window covers the desktop. It stays open only while it plays. |

It does not ask for the Internet: it reads nothing online and sends nothing anywhere. You can drag Webamp's windows around: the widget follows them, and its page grows to the right and down when you take a window past it.

## Build it yourself

The `.vinywidget` is a ZIP without compression with `manifest.json` first and the files the page loads. To build it from this folder:

```
python tools/pack.py
```

It writes `dist/webamp.vinywidget`. You can also make it with VinyDesk: **Create**, choose this folder, then **Create .vinywidget**.

To learn more about making widgets, see the guide for creators inside the VinyDesk Studio (**Create**).

## Licenses

- **Webamp** (`webamp/`): MIT License, Copyright (c) 2015 Jordan Eldredge. See [`webamp/LICENSE.txt`](webamp/LICENSE.txt). The Webamp file also contains open-source libraries Webamp is built with, each under its own license.
- **Milkdrop**: [butterchurn](https://github.com/jberg/butterchurn) and [butterchurn-presets](https://github.com/jberg/butterchurn-presets), MIT License, Copyright (c) 2013-2018 Jordan Berg. See [`licenses/`](licenses). The presets were made by many people of the Milkdrop community; if you made one and want it credited differently or removed, [open an issue](https://github.com/Hemobrutal/webamp-vinywidget/issues).
- **This adaptation** (`index.html`, `manifest.json`, `tools/`, the READMEs): MIT License, Copyright (c) 2026 Hemobrutal. See [`LICENSE.txt`](LICENSE.txt).
- [`NOTICE.txt`](NOTICE.txt) lists all of this, and travels inside the `.vinywidget`.

Winamp is a trademark of its owner. This project is not affiliated with it.
