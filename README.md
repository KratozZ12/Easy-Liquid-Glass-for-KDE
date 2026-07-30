## **Easy Liquid Glass Tutorial**

Simple tutorial to have liquid glass in **KDE** Nobara (or another distro)
<img width="1080" height="607" alt="image" src="https://github.com/user-attachments/assets/3009e7e4-4657-4e0d-8b7c-445f4c6c90d5" />

### 1.Install Better Blur DX
Make sure it's the right version for your KWin (I had issues with that)

https://github.com/xarblu/kwin-effects-better-blur-dx

### 2.Install Custom Plasma Style "Sumac Molten Glass"

https://store.kde.org/p/2326896
 
### 3.Desactivate Kwin Blur Config

```bash
$ kwriteconfig6 --file kwinrc --group Plugins --key blurEnabled false
```
### 4.Customize Blur

System Settings → Window Management → Desktop Effects → **Better Blur DX**

You can do this on your own, it's pretty easy, but I'll leave my config here anyway

<img width="656" height="499" alt="image" src="https://github.com/user-attachments/assets/0f3ad260-7bc0-4432-a53c-6a44cc592956" />

<img width="656" height="499" alt="image" src="https://github.com/user-attachments/assets/cd458515-7f9f-416e-9a54-197a75a8624c" />

