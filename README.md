# AC4-Resynced-2013-Hidden-Blade-SFX
Classic 2013 Hidden Blade &amp; Assassination SFX mod for Assassin's Creed: Black Flag Resynced (PC).
## Nexus Mods
A script-free manual installation package is also hosted on **[Nexus Mods — 2013 Black Flag Hidden Blade Sound Overhaul](https://www.nexusmods.com/assassinscreedblackflagresynced/mods/684)** — if you enjoy the mod, feel free to leave an Endorsement or feedback there!
# Classic 2013 Hidden Blade & Assassination SFX
**for *Assassin's Creed: Black Flag Resynced* (PC)**

Restores the crisp, iconic **2013 *Assassin's Creed IV: Black Flag*** hidden-blade and assassination impact sound effects inside *Assassin's Creed: Black Flag Resynced*, replacing the remaster's heavy booming cinematic assassination layer with 8 distinct original 2013 recordings re-encoded to native 48 kHz Wwise 2022.1 Opus.

All 3D hidden-blade models, outfits, animations, and other game files remain completely untouched.

---

## Downloads
Grab the latest release from the **[Releases](../../releases)** page:

| Version | Highlights | Recommended For |
|---|---|---|
| **v1.2 — Punchy Edition** *(Latest)* | Fixed loudness + boosted stealth & bush assassination punch (`+1.5 dB` blade metal, `+2.5 dB` flesh impact, zero clipping), 8 distinct 2013 recordings, seamless upgrade from v1.0 | **Most players (Recommended)** |
| **v1.0 — Initial Release** | Softer loudness mix (`-3` to `-8 dB` below vanilla) | Players who prefer a quieter, subtler blade sound |

> **Note:** GitHub Releases include the **One-Click Installer** (`Install_Mod.bat` / `Uninstall_Mod.bat`). A script-free manual archive is also available on Nexus Mods.

---

## One-Click Installation (Recommended)
1. Close *Assassin's Creed: Black Flag Resynced* completely.
2. Download the latest `*_Installer.zip` from **[Releases](../../releases)** and extract the entire archive to a writable folder.
3. Double-click **`Install_Mod.bat`**:
   - Automatically detects your Steam / Ubisoft Connect / Epic installation (or lets you drag-and-drop your game folder).
   - Creates a SHA-256 verified backup of your vanilla `DataPC_boot_sound_patch_01.forge` in `backup/`.
   - Installs and verifies the modded archive atomically.
4. Launch the game and assassinate a guard to hear the classic 2013 SFX!

### Uninstallation
- Double-click **`Uninstall_Mod.bat`** to restore your verified vanilla backup automatically, **or** run **Verify integrity of game files** in Steam / Ubisoft Connect / Epic.

---

## Manual Installation
1. Back up your original `DataPC_boot_sound_patch_01.forge` from the game root directory (e.g. `...\steamapps\common\Assassin's Creed Black Flag Resynced\`).
2. Copy `DataPC_boot_sound_patch_01.forge` from the release ZIP into your game root directory and overwrite when prompted.

---

## Technical Integrity
- **Target Archive**: `DataPC_boot_sound_patch_01.forge` (TOC entry `65` only; all other 70/71 entries remain byte-identical).
- **Audio Format**: Native 48 kHz mono Wwise 2022.1 Opus (`0x3041`, 160 kbps VBR, 20 ms frames), transparent soft-knee peak limiting (`< -0.5 dBFS`, zero clipping).
- **Verified Structure**: 560/560 Anvil Adler-32 block checksums, HIRC `uInMemoryMediaSize` synchronized, 69 banks / 7,005 DIDX records / 0 errors.

### SHA-256 Checksums
- **v1.2 Forge** (`DataPC_boot_sound_patch_01.forge`): `0BCEA1E0E75A5D3DC4489F2889EF23152EF121B542440DB77A6736D35A3D9668`
- **v1.0 Forge** (`DataPC_boot_sound_patch_01.forge`): `15848F1DE03961734C915DE6EC25231249657DCA74EF4695F1894AEDE84099D1`
- **Vanilla Forge** (`DataPC_boot_sound_patch_01.forge`): `1A6C80C5C42A0B09F08E7C8D67164442E71197130454E86C3F400475EDB23BAD`

---

## 中文快速使用说明
1. 前往右侧 **[Releases](../../releases)** 下载最新的 **`v1.2 - Punchy Edition (One-Click Installer)`** 压缩包并完整解压。
2. 关闭游戏后，双击运行 **`Install_Mod.bat`** 即可自动识别游戏目录、备份原版文件并完成安装与 SHA-256 校验（已装 v1.0 的玩家也可直接覆盖升级）。
3. 如需还原原版音效，随时双击 **`Uninstall_Mod.bat`** 或在 Steam / Ubisoft Connect 中验证游戏文件完整性。

---

## Disclaimer
This is an unofficial fan-made audio mod. *Assassin's Creed* is a trademark of Ubisoft Entertainment.
