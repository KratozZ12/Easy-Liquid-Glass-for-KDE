## **Easy Liquid Glass Tutorial**

Simple tutorial to have liquid glass in **KDE** Nobara (or another distro)
<img width="1080" height="607" alt="image" src="https://github.com/user-attachments/assets/3009e7e4-4657-4e0d-8b7c-445f4c6c90d5" />

### 1. Install Better Blur DX
Make sure it's the right version for your KWin.

https://github.com/xarblu/kwin-effects-better-blur-dx

> **Known issue:** after installing, the effect may not show up under Desktop Effects even though it's actually loaded. Check with:
> ```bash
> $ qdbus org.kde.KWin /Effects org.kde.kwin.Effects.listOfEffects
> ```
> If it shows up there but not in the UI, it's a KWin plugin version (IID) mismatch — the plugin was built against a different KWin version than the one installed. Fix it with a full system update and reboot:
> ```bash
> $ sudo dnf update
> ```

### 2. Install Custom Plasma Style "Sumac Molten Glass"

https://store.kde.org/p/2326896

### 3. Deactivate KWin's native Blur

This prevents it from conflicting with Better Blur DX (running both at once silently breaks refraction):

```bash
$ kwriteconfig6 --file kwinrc --group Plugins --key blurEnabled false
```

### 4. Set the panel to Transparent

Refraction only shows up if the panel background is fully **Transparent** — "Adaptive" isn't enough, since it needs something behind it to distort at all times.

Right-click panel → Edit Panel → Panel background opacity → **Transparent**

### 5. Customize Blur

System Settings → Window Management → Desktop Effects → **Better Blur DX**

You can do this on your own, it's pretty easy, but I'll leave my config here anyway

> **Heads up:** Refraction Strength defaults to **0**. If your panel just looks like plain blur with no distortion after enabling the effect, this is why — turn it up manually.

<img width="656" height="499" alt="image" src="https://github.com/user-attachments/assets/0f3ad260-7bc0-4432-a53c-6a44cc592956" />

<img width="656" height="499" alt="image" src="https://github.com/user-attachments/assets/cd458515-7f9f-416e-9a54-197a75a8624c" />

### 6. Apply changes

For compiled KWin effects like this one, a simple "Apply" isn't always enough — **log out and back in** to make sure the new values are actually loaded.

--------

# **Plasmoids and Wallpaper**
### 1.Wallpaper
https://motionbgs.com/castle-beyond-the-clouds

### 2.Taskbar Media Plasmoid
https://github.com/ccatterina/plasmusic-toolbar

### 3.Calendar
https://www.opendesktop.org/p/2147850

