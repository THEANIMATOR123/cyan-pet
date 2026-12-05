# Cyan Pet

Cyan is a small desktop stick figure with a standing pose, gravity, and hand-drawn walking poses.

## Windows preview

1. Download **Cyan-Pet-v1.0.0-Windows-x64.zip** and extract it to a folder.
2. Double-click **Cyan Pet.exe**. No separate .NET download is needed.
3. Drag Cyan to move him. Right-click him for **Go for a walk**, **Stand still**, and **Quit Cyan Pet**.

The Windows build targets 64-bit Windows 10 or 11, but has **not been run on Windows yet**. Gravity and walking logic were simulated on a Mac. The unsigned executable may trigger a Windows security warning; only run it if you trust the download. Gravity lands at the primary display's work-area floor, normally just above the taskbar. This preview does not yet land on other windows or the taskbar itself, boop icons, or grab app icons.

## macOS

1. Download **Cyan-Pet-v1.0.0-macOS.zip** and double-click to unzip.
2. Drag **Cyan Pet.app** to Applications and double-click it.
3. This app is not notarized or signed by an identified Apple developer. macOS may block it. Only if you trust it, see [Apple's instructions for opening an app by overriding security settings](https://support.apple.com/guide/mac-help/open-an-app-by-overriding-security-settings-mh40617/mac). Apple warns this bypass carries a security risk.

Tested on macOS 26.6.2 on Apple silicon; other macOS versions and Intel Macs have not been tested. Drag Cyan, then right-click him or click **◉** in the menu bar for controls and **Quit Cyan Pet**. Choose **Go for a walk** or **Stand still**; standing still keeps gravity on.

**Boop an icon** uses a temporary visual overlay; it does not move the Finder icon. **Grab Selected App Icon** requires a selected desktop application or app alias and can open that application. Finder automation and screen recording permissions may be requested for icon interactions and Dock detection. The app captures desktop/Dock images temporarily for those features and removes the temporary files after use. Features may not work without permission. The app has no network functionality.

Mac window and Dock landings passed simulated tests but have not been observed live.
