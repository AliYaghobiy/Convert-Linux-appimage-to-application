# 🚀 Qv2ray AppImage Installation Guide (Linux)

Easily add **Qv2ray** (or any AppImage app) to your Linux application menu with a custom name and icon.  
Follow these simple steps:

---

## 📂 1. Create a directory for AppImage & icons

```bash
mkdir -p ~/.local/apps
```

Copy your **AppImage** and **icon** into this folder:

```bash
cp /path/to/your/directory/Qv2ray.AppImage ~/.local/apps
cp /path/to/your/directory/icon.png ~/.local/apps
```

---

## ⚙️ 2. Make the AppImage executable

```bash
sudo chmod +x ~/.local/apps/Qv2ray.AppImage
```

---

## 🖥️ 3. Create a `.desktop` entry

Go to the applications directory:

```bash
cd ~/.local/share/applications/
```

Create a new desktop entry file:

```bash
nano qv2ray.desktop
```

Paste the following:

```ini
[Desktop Entry]
Type=Application
Name=Qv2ray
Exec=/home/YourName/.local/apps/Qv2ray.AppImage
Icon=/home/YourName/.local/apps/icon.png
Terminal=false
Categories=Utility;
```

---

## 📝 4. Explanation of key fields

| Field        | Description |
|--------------|-------------|
| **Name**     | The display name in your applications menu. Change `"Qv2ray"` to anything you like. |
| **Exec**     | Path to your AppImage file. Replace `YourName` with your actual Linux username. |
| **Icon**     | Path to your icon file. Again, replace `YourName` accordingly. |
| **Terminal** | If `false` (recommended), runs without terminal. If `true`, opens terminal with logs. |

---

## ✅ 5. Finished!

After completing these steps, your app will appear in your system's application menu with the name and icon you set.

---

## 📷 Preview

*(Optional – Add a screenshot of your app in the menu here)*

![App in menu preview](./screenshot.png)

---

💡 **Tip:** This method works for any AppImage application, not just Qv2ray!
