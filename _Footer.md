# How to Install Mods in Minecraft Java Edition

## Prerequisites
Before installing mods, ensure you have:
- ✔️ **Minecraft Java Edition** ([purchased from official site](https://www.minecraft.net/))
- ✔️ **Java** ([latest version](https://java.com/download))
- ✔️ **Updated graphics drivers**

---

## Step 1: Install Minecraft Forge
1. Visit the [official Forge website](https://files.minecraftforge.net)
2. Select your Minecraft version (e.g., `1.20.1`)
3. Download the **Recommended** installer (click `Installer` button)
4. Run the installer:
   - **Windows**: Double-click `.jar` → Select `Install client` → OK
   - **Mac/Linux**: Open Terminal → Run:
     ```bash
     java -jar [downloaded-forge-file].jar
     ```

---

## Step 2: Download Mods
⚠️ **Only use trusted sources!** Recommended sites:
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/quality-railway)
- [Modrinth](https://modrinth.com/mod/quality-railway)

**Important checks**:
- ✅ Mod matches your Minecraft version
- ✅ File extension is `.jar` or `.zip` (never `.exe`!)
- ✅ Verified number of downloads

---

## Step 3: Install Mods
### Locate your `.minecraft` folder:
| OS | Path |
|----|------|
| Windows | `%appdata%\.minecraft` |
| Mac | `~/Library/Application Support/minecraft` |
| Linux | `~/.minecraft` |

1. Create a `mods` folder (if missing)
2. Place downloaded mod files inside
3. Correct folder structure:
   ```path
   .minecraft/
   └── mods/
       ├── awesome_mod-1.20.1.jar
       └── utility_mod-1.20.1.zip