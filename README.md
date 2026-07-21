[🇬🇧 English](./README.md) | [🇨🇳 简体中文](./README_CN.md) | [🇯🇵 日本語](./README_JA.md)

---

# 📁 My-Spiritual-Solace

> **"Bringing our favorite characters to life on the screen"**

Welcome to **My-Spiritual-Solace**! This is a collaborative repository maintained by our team to share **Live2D dynamic models and project resources**.

Since we are amateur creators learning and experimenting as we go, the exported Live2D models may not have the same level of refinement or motion smoothness as commercial-grade productions. This project was established purely to share our creations with the community for learning and exchange—it is not a private personal vault. You are more than welcome to download, test, and customize these models!

> 📢 **Continuous Update Notice**: This repository is an ongoing project! We will **continuously update and upload** new character Live2D models, rigging projects, and retouched source files as our team crafts them. Stay tuned!

---

## 🛠️ Workflow & Tools

To transform static character illustrations into interactive Live2D models, our collaborative workflow utilizes the following tools:

1. **SeeThrough**: Used for automatic layer separation of original illustrations, quickly exporting initial layered PSD files.
2. **Photoshop (PS)**: Used for manual retouching, redrawing missing details, and repairing gaps or edges left after AI layer separation.
3. **Stretchy Studio**: Used for importing retouched PSDs, generating meshes, and rigging bones to create `.cmo3` project files.
4. **Live2D Cubism**: Used for final physics adjustments, motion refinement, and exporting the ready-to-use `.moc3` model files.

---

## 📂 Repository Structure

To prevent path encoding errors across different platforms or software, all character directories use pure English names:

```text
/
├── character_name/                  # Character dedicated directory (English naming only)
│   ├── character_name-preview.png   # Preview illustration
│   ├── src/                         # .psd source files & .cmo3 rigging project
│   └── model/                       # .moc3 final model & associated files
└── README.md
```

---

## 🍽️ How to Use

The table below lists the available models and resources in this repository.  
👉 **Click the character name link on the left to enter their dedicated folder and download the corresponding `.moc3` models, `.cmo3` projects, and PSD source files:**

| Character Name | Preview | Included Resources |
| :--- | :---: | :--- |
| [Phoebe Jubi (菲比啾比)](./phoebe_jubi/) | <img src="./phoebe_jubi/phoebe-jubi-preview.png" width="150" alt="Preview"> | `.moc3` Model + `.cmo3` Project + `PSD` Source Files |
| [Murasame (丛雨 / ムラサメ)](./murasame/) | <img src="./murasame/murasame-preview.png" width="150" alt="Preview"> | `.moc3` Model + `.cmo3` Project + `PSD` Source Files |

> 💡 **Usage Guide**:
> * **Direct Use**: Download the `.moc3` and associated files from the character folder to load them directly into software like **VTube Studio**, **Live2DViewerEX**, or desktop live wallpaper apps.
> * **Customization**: If you want to adjust model physics or animations, you can open the `.cmo3` project file in **Live2D Cubism**, or edit the PSD layers in **Photoshop**.

---

## 📜 License & Guidelines

* **License**: All resources in this repository are for **personal learning, research, and communication only**. Please respect the rights of original artists and copyright holders. **Commercial use is strictly prohibited**.
* **Contributions**: If you have customized a model, optimized rigging, or created new animations, you are very welcome to submit a PR to share with us!
* **Technical Notes**:
  * **Q: Why are there visible gaps or uncolored edges during large model movements?**
    A: This may be due to blind spots we missed during manual retouching. Feel free to report them to us so we can fix them in future updates.

---

## 💖 Special Thanks

The presentation of this project would not be possible without the hard work and support of our team members. Special thanks to:

* **Thanks to 蛋妞**: For providing exquisite original illustrations and art asset support!
* **Thanks to 冰神大人**: For the extensive and meticulous manual retouching and layer redrawing of the AI-separated PSD files!

It is thanks to everyone's passion and effort that these static characters can vividly come to life on our screens!

---

### ⚠️ Disclaimer

This repository is intended solely for technical communication and resource sharing. If any copyright holder requests the removal of content, please contact us via Issues, and we will handle it promptly. Please conduct technical exchanges under the core premises of legality and mutual respect.

---

*"In the world of code, our beloved characters will remain forever vivid."*