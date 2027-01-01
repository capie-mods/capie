---
description: How to install CAPIE 1.5.0 on Windows step by step, how to check that it runs, and what to do when a mod says CAPIE is missing.
---

# Install

A mod built on CAPIE needs three parts. When CAPIE does not load, one of them is usually
missing:

| Part | What it is | Where it comes from |
|---|---|---|
| The mod you want | for example Rename Anything | Steam Workshop |
| **CAPIE** (mod) | a small switch mod with no game content; while it is enabled in the playset, CAPIE loads | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3819929471) |
| **CAPIE** (program) | the native part: launcher, runtime DLLs and the optional proxy | installed once with a PowerShell setup script |

Subscribing to the mods does not install the program. Without it, a mod built on CAPIE runs
only the parts that need no native code, and usually says that CAPIE is missing.

## Before you start

- Windows 10 or 11. CAPIE runs only on Windows.
- Hearts of Iron IV 1.20.2.1 from Steam. The main menu shows the version in its bottom left
  corner. CAPIE 1.7.6 and 1.7.5 support only this build (CAPIE 1.7.4 supported only 1.20.2.0, CAPIE 1.7.3 supported only 1.20.1.0, CAPIE 1.7.2 supported only 1.20.0.0, CAPIE 1.6.2, 1.7.0 and 1.7.1 supported only 1.19.5.0). On any other build the game starts without
  CAPIE. Copies from other stores have a different `hoi4.exe` and are not supported.
- Windows PowerShell 5.1, which comes with Windows, or PowerShell 7. You do not need
  administrator rights.
- No local copy of the CAPIE mod in `Documents\Paradox Interactive\Hearts of Iron IV\mod`
  with the same name as the Workshop item. When two mods have the same name, the game loads
  the local one and skips the Workshop one.
- About 5 minutes.

## Step 1: subscribe to the mods

1. Subscribe to the mod you want to play.
2. Subscribe to **[CAPIE](https://steamcommunity.com/sharedfiles/filedetails/?id=3819929471)**.
3. Wait until Steam has downloaded both (Steam, View, Downloads).

If you skip the Workshop CAPIE mod, the setup puts a local copy named "CAPIE (local copy)" in
your mod folder. Use one or the other, never both.

## Step 2: install the CAPIE program

The setup adds the CAPIE launcher to the Hearts of Iron IV launch options in Steam. Steam
keeps these options in `localconfig.vdf` and rewrites that file while it runs, so **Steam must
be closed** during this step. The setup can close Steam for you and start it again afterwards.

### Way A: one PowerShell line (recommended)

1. Press ++win++, type `PowerShell` and open **Windows PowerShell**. "Run as administrator" is
   not needed.
2. Paste this line and press ++enter++:

    ```powershell
    irm https://github.com/capie-mods/capie/releases/latest/download/install.ps1 | iex
    ```

3. A menu opens. Choose **Install or update** and press ++enter++.
4. Answer the questions:

    | Question | Answer |
    |---|---|
    | Add the CAPIE launcher to the HOI4 Steam launch options? | ++enter++ (yes) |
    | Steam is running. Close Steam now so the launch option can be changed? | ++enter++ (yes) |
    | Start Steam again? | ++enter++ (yes) |

    The Steam question appears only when Steam is running. With several Steam accounts on the
    computer, the menu changes all of them and lists them.

5. Wait for the **Summary**. "Installed" should name CAPIE 1.5.0 and "Steam" should say
   "started by Steam". If a step failed, the summary names the log file; see
   [If it does not work](#troubleshooting).

The setup installs the newest signed release into `%LOCALAPPDATA%\RenameAnything`. With the
launcher method it does not touch the game folder. The folder name comes from the first mod
built on CAPIE and is the same for every mod.

!!! note "What `irm | iex` does"

    It downloads the setup script from the latest CAPIE release on GitHub and runs it at once,
    with your user rights. Before installing anything, the script checks the release against a
    signed manifest and SHA-256 hashes. No one checks the script itself before it runs. If you
    want to read it first, use way B.

### Way B: download the files yourself

1. Open the [latest CAPIE release](https://github.com/capie-mods/capie/releases/latest) and
   download `CAPIE-1.5.0-win64.zip` and `install.ps1` into one folder (for example
   `Downloads\CAPIE`). Do not unpack the ZIP. To check the downloads, compare
   `Get-FileHash .\install.ps1` with `SHA256SUMS.txt` from the same release.
2. Open that folder in File Explorer, click the address bar, type `powershell` and press
   ++enter++. PowerShell opens in that folder.
3. Run:

    ```powershell
    powershell -ExecutionPolicy Bypass -File .\install.ps1 -Install -SteamLaunchOption -PackagePath .\CAPIE-1.5.0-win64.zip
    ```

4. This way asks plain text questions. At "Add the selected loading method to the HOI4 Steam
   launch options? [y/N]", type `y` and press ++enter++. ++enter++ alone means no. If you have
   several Steam accounts, type the number of the account you play on, or `A` for all. Answer
   the Steam questions as in way A.

The script checks the ZIP against the SHA-256 hash written into it before unpacking, then
checks every file inside.

## Step 3: enable the mods in your playset

1. Start the game from Steam (**Play**). The Paradox Launcher opens.
2. Open **Playsets** and enable your mod and **CAPIE** in the playset you play with. Their
   order does not matter.
3. Close the Paradox Launcher.

The CAPIE mod is the on/off switch. The CAPIE launcher reads the playset the Paradox Launcher
saves (`dlc_load.json`) and loads CAPIE only when the CAPIE mod is enabled there. Disable the
mod and the next start is the plain game.

## Step 4: start the game the right way

<figure class="diagram" markdown="span">
  ![Launch chain: Steam Play or a shortcut starts the CAPIE launcher, which starts the Paradox Launcher. On version 1.20.2.1 CAPIE is loaded into that game only. On an unknown version the game starts without CAPIE.](assets/shared/diagrams/launch-chain.svg)
  <figcaption>Play in Steam starts the CAPIE launcher, which starts the Paradox Launcher and then the game.</figcaption>
</figure>

1. Press **Play** in Steam. This runs the CAPIE launcher, which opens the Paradox Launcher as
   usual.
2. In the Paradox Launcher, pick the playset with the CAPIE mod and press **Play**.
3. Wait in the main menu for about **20 seconds**. CAPIE loads once the main menu is ready,
   never earlier.

!!! warning "These starts do not load CAPIE"

    - Pressing Play in a Paradox Launcher that was **already open** before you pressed Play in
      Steam. Close the Paradox Launcher completely first.
    - The game's own desktop shortcut, a shortcut to `dowser.exe` or `hoi4.exe`, or starting
      the game from the Paradox Launcher's library.

## Step 5: check that CAPIE is running

1. Open `%LOCALAPPDATA%\RenameAnything\launcher.log`. The line
   `CAPIE loaded into pid=...` from the last start means CAPIE runs.
2. Mods built on CAPIE usually show their own status. Rename Anything, for example, shows
   "CAPIE 1.7 loaded" in its editors.

The CAPIE mod shows nothing in the main menu. Up to version 1.1.1 it added a CAPIE mark there,
but the mark needed a copy of the game's main menu file, and that copy replaced the main menu of
total conversions such as Kaiserreich. Since 1.1.2 the mod ships no interface file.

## If it does not work { #troubleshooting }

### First: read the launcher log

The CAPIE launcher writes every decision to `%LOCALAPPDATA%\RenameAnything\launcher.log`. Press
++win+r++, paste `%LOCALAPPDATA%\RenameAnything`, press ++enter++ and open `launcher.log`.
Read the lines from the last start:

| Line in the log | Meaning | What to do |
|---|---|---|
| no new lines, or no `launcher.log` | the game was not started through the CAPIE launcher | check the Steam launch option (below) and start with Play in Steam |
| `playset disabled: CAPIE mod not enabled in the playset` | the CAPIE mod was off in the playset you started | enable the CAPIE mod ([step 3](#step-3-enable-the-mods-in-your-playset)) |
| `playset unknown: ...` | `dlc_load.json` could not be read | start once from the Paradox Launcher with your playset, then try again |
| `game ... sha256=... (unknown build)` | your game is not 1.20.2.1 from Steam | see [Wrong game version](#wrong-version) |
| `bundle check failed: ...` | CAPIE files are damaged or changed, often by an antivirus | run the setup again and choose Install or update |
| `injector exit code 13` | Windows did not let CAPIE's DLL load, usually Smart App Control | see [Smart App Control](#smart-app-control) |
| `no game appeared in the started tree in time` | the game was started by another, already open Paradox Launcher | close the Paradox Launcher, then press Play in Steam |
| `CAPIE loaded into pid=...` | CAPIE is running | if your mod still says it is missing, wait 20 seconds in the main menu and look again |

### A mod says CAPIE is missing although the CAPIE mod is enabled

Work through these in order and test after each one:

1. Check the Steam launch option: Steam, Library, right-click Hearts of Iron IV, Properties,
   General, **Launch Options**. It must contain
   `"...\RenameAnything\current\RenameAnythingLauncher.exe" %command%`. If it is empty, the
   setup could not change it, usually because Steam was running. Close Steam completely (Steam
   menu, **Exit**, not the window's X), run the setup again, choose **Install or update**, and
   answer yes to the Steam questions.
2. With several Steam accounts: each account has its own launch options. Way A changes all of
   them. With way B, run it again and pick the account you play on, or `A`.
3. Close every Paradox Launcher window, including the one in the tray next to the clock, then
   press Play in Steam.
4. Wait 20 seconds in the main menu before you load a game.
5. Look for a local copy of the mod or of CAPIE in
   `Documents\Paradox Interactive\Hearts of Iron IV\mod`, and remove it or rename it in its
   `descriptor.mod`.
6. Check your antivirus. Some antivirus programs block or quarantine CAPIE, because it loads
   code into the game. Look in the antivirus history for `RenameAnythingLauncher.exe`,
   `capie_core.dll`, `capie_editor.dll` or `capie_injector.exe`, and restore or allow them as
   described in [The antivirus blocked a CAPIE file](#antivirus). Then run the setup again.
7. On Windows 11, check Smart App Control. While it is on, CAPIE cannot load (see
   [Smart App Control](#smart-app-control)); the proxy method does not help there either.
8. If none of this helps, use the [proxy method](#proxy).

### The setup does not offer to change the launch options

- The Steam step needs a Steam installation the setup can find. It reads the Steam folder from
  the registry. If that fails, run way B with `-SteamRoot "D:\Path\To\Steam"`.
- If you answered no, or Steam did not exit within 60 seconds, the step was skipped. The setup
  asks Steam to exit with `steam.exe -shutdown` and never kills it. Close Steam yourself (Steam
  menu, Exit) and run the setup again.
- You can also set it by hand. In Launch Options, type the full path of
  `RenameAnythingLauncher.exe` in `%LOCALAPPDATA%\RenameAnything\current`, in quotes, followed
  by ` %command%`.

The setup keeps your own launch options. It makes a byte-exact backup of `localconfig.vdf`
first and restores it if the result differs from what it expected:

| Before | After |
|---|---|
| (empty) | `"…\RenameAnything\current\RenameAnythingLauncher.exe" %command%` |
| `-debug_mode` | `"…\RenameAnythingLauncher.exe" %command% -debug_mode` |
| `"C:\other.exe" %command% -x` | `"C:\other.exe" "…\RenameAnythingLauncher.exe" %command% -x` (the log notes the other wrapper) |

### PowerShell errors

- "Running scripts is disabled on this system" means you ran `.\install.ps1` directly. Use the
  `powershell -ExecutionPolicy Bypass -File .\install.ps1 ...` line from way B, or way A.
- If Windows blocks the downloaded file, run `Unblock-File .\install.ps1` in the same folder
  and try again.
- "irm is not recognized" means you are in the old Command Prompt (`cmd`), not PowerShell.
  Open Windows PowerShell as in step 2.
- A failed signature or hash check means the download was incomplete or changed. Delete the
  files, download them again, and do not mix files from different releases.
- "Get-FileHash : The file 'version.dll' cannot be read: ... contains a virus or potentially
  unwanted software" came from the setup of CAPIE 1.6.0 and older. See the next section.
- "Release manifest: invalid ZIP name." came from the setup of CAPIE 1.7.5 and older on Windows
  set to Turkish or Azerbaijani. Run the PowerShell line of way A again: it fetches the newest
  setup, which works in every language. `Update CAPIE.bat` of an older version still runs its
  old setup, so use way A once.
- "Exception calling 'DownloadData' ... (403) Forbidden" means GitHub refused the request: it
  allows only a limited number of requests per hour from one internet address, and a VPN or a
  shared network uses them up quickly. Wait an hour and try again. Since CAPIE 1.7.6 the setup
  then downloads the release directly and says so.
- Some antivirus programs warn about the PowerShell line of way A itself, because it runs a
  script downloaded from the internet. Use way B instead: download the files, read `install.ps1`
  if you like, and check its SHA-256 against `SHA256SUMS.txt` on the release page.

### The antivirus blocked a CAPIE file { #antivirus }

Some antivirus programs, Microsoft Defender among them, report the optional proxy `version.dll`
as a threat (Defender calls it `Trojan:Win32/Posilod.CA!cl`). This is a false positive: the file
loads CAPIE into the game, and loading code into another program is something malware does too.
Windows then says that a file "contains a virus or potentially unwanted software", or that the
`RenameAnything` folder contained a potentially unwanted file, and the update stops.

Since CAPIE 1.6.1 the default launcher method no longer needs `version.dll`. It is a separate
download (`CAPIE-x.y.z-proxy-win64.zip`) that only the [proxy method](#proxy) fetches, so a
normal install or update never touches it. If an older setup stopped on `version.dll`, run the
newest setup (Step 2, way A); it downloads the newest setup script from the release page.

If the setup still reports a blocked file, it names the file, its folder and its SHA-256. To
continue:

1. Open **Windows Security**, **Virus & threat protection**, **Protection history**.
2. Select the entry for that file. Check that its path is the one the setup named, under
   `%LOCALAPPDATA%\RenameAnything` or, for the proxy, the game folder.
3. Choose **Actions**, then **Restore** for a quarantined file, or **Allow on device** for a
   blocked one. With another antivirus, restore the file from its quarantine, or add that one
   file as an exception.
4. Run the setup again and choose **Install or update**.

You can check a restored file first: in PowerShell, `Get-FileHash "<path of the file>"` must
show the same SHA-256 as `release-manifest.json` and `SHA256SUMS.txt` on the
[release page](https://github.com/capie-mods/capie/releases/latest). Please do not turn your
antivirus off; allowing that one file is enough.

### Windows Smart App Control blocks CAPIE { #smart-app-control }

Smart App Control in Windows 11 lets a program load only files that are signed with a code
signing certificate or that Microsoft already knows. CAPIE's files are not code-signed yet, so
with Smart App Control on, Windows stops `capie_core.dll` from loading into the game. The game
starts normally, but without CAPIE: mods say CAPIE is missing, and `launcher.log` shows
`injector exit code 13`.

To check: open **Windows Security**, **App & browser control**, **Smart App Control settings**.
If it says **On**, this is the cause. The Windows event log shows it too: **Event Viewer**,
**Applications and Services Logs**, **Microsoft**, **Windows**, **CodeIntegrity**, **Operational**,
an event 3077 that names `capie_core.dll`.

Smart App Control has no exception for a single file, so CAPIE cannot run while it is on. Signed
release files are planned. Whether to turn Smart App Control off is your decision; it protects
your whole computer, not just the game, and on some Windows versions it cannot be turned on again
without resetting Windows. CAPIE does not ask you to turn it off.

### Wrong game version { #wrong-version }

CAPIE 1.7.6 and 1.7.5 work only with Hearts of Iron IV 1.20.2.1 from Steam (CAPIE 1.7.4 only with 1.20.2.0, CAPIE 1.7.3 only with 1.20.1.0, CAPIE 1.7.2 only with 1.20.0.0, CAPIE 1.6.2, 1.7.0 and 1.7.1 only with 1.19.5.0, CAPIE 1.6.1 only with 1.19.4.2, CAPIE 1.6.0 and 1.5.2 only with 1.19.4.1, CAPIE 1.5.1 only with 1.19.4.0, CAPIE 1.5.0 only with 1.19.3.0). On any other build,
including a beta branch, the game starts without CAPIE and shows a short notice. In Steam,
open Properties, **Betas**, and choose "None". A yellow "not supported" warning in the Paradox
Launcher's mod list only compares a mod's `supported_version` with your game and blocks
nothing; CAPIE goes by the `hoi4.exe` build, which the main menu shows. After a game
patch, update CAPIE by double-clicking `Update CAPIE.bat` in `%LOCALAPPDATA%\RenameAnything`
(see [Updates](#updates)). See [Game updates](game-updates.md) for what happens after a patch.

### Proxy method { #proxy }

If the launcher method does not work for you, a `version.dll` next to `hoi4.exe` can load
CAPIE instead. This method adds one file to the game folder and ignores the CAPIE mod switch.
With the activation below it needs no Steam launch option, and CAPIE loads in every game you
start while it is installed.

1. Run the setup once more and choose **Uninstall**, so the two methods do not overlap.
2. Download the release files as in way B, plus `CAPIE-x.y.z-proxy-win64.zip` from the same
   release (since CAPIE 1.6.1 the proxy is a separate download; without the file the setup
   downloads it itself). Then run, in that folder:

    ```powershell
    powershell -ExecutionPolicy Bypass -File .\install.ps1 -Install -PackagePath .\CAPIE-1.5.0-win64.zip -LoadMethod Proxy -ProxyActivation Config
    ```

3. Start the game any way you like. The proxy writes its log to
   `%LOCALAPPDATA%\RenameAnything\proxy.log`.

If the setup cannot write to the game folder, run PowerShell as administrator for this step.
The setup never replaces a `version.dll` it did not install. If another mod or tool already
has one there, this method cannot be used. Antivirus programs flag `version.dll` more often
than the launcher; if yours does, see [The antivirus blocked a CAPIE file](#antivirus).

To switch it off, delete `%LOCALAPPDATA%\RenameAnything\proxy.enabled`, or uninstall.

Without `-ProxyActivation Config` the proxy loads CAPIE only when the game gets the `-capie`
argument, and the setup can add that argument to the Steam launch options. Shortcuts work only
with the launcher method.

### Still stuck

Open an issue on [GitHub](https://github.com/capie-mods/capie/issues) and include:

- your game version from the main menu,
- what the Steam launch options contain,
- `launcher.log`, and `bootstrap.log` from the same folder if the setup failed.

The logs contain paths and process ids, never names you typed.

## Multiplayer

With CAPIE loaded the game is not declared multiplayer compatible. CAPIE has not been tested
in multiplayer. Before you play multiplayer, disable the CAPIE mod in your playset, or run the
setup and choose **Disable**. Disable removes CAPIE from the Steam launch options and keeps the
files. See [Multiplayer](multiplayer.md).

## Updates

CAPIE never checks for updates in the background. The easiest way to update is to double-click
**`Update CAPIE.bat`** in `%LOCALAPPDATA%\RenameAnything` (paste that folder into the address bar
of File Explorer). Every install and update writes it. It runs the local copy of the setup
(`setup\install.ps1`, checked against its SHA-256 first) with `-Update` in a window that stays
open until you press a key. Close the game and the Paradox Launcher first. If you chose a
shortcut during setup, **Update CAPIE** in the Start menu (and next to the game shortcut) starts
the same file. The update also refreshes that local setup copy with the newest signed one, used
from the next update on. Alternatively, run the one-line command again and choose **Install or
update**. (If your Windows user folder name contains a `%...%` pair, double-clicking does not
work; use the one-line command.) The setup accepts a release only when its manifest carries
the signature of the key built into the script, its tag matches the manifest, and every file
matches the SHA-256 in the manifest. If you already have the newest version, it repairs the
installation instead. Steam points at the `current` folder link, so an update does not change
the launch options again. If your antivirus stops an update, see
[The antivirus blocked a CAPIE file](#antivirus).

With the downloaded script from way B:

```powershell
.\install.ps1 -CheckUpdate   # one request: newest version, and whether it supports your hoi4.exe
.\install.ps1 -Update        # install, or update to the newest signed release
.\install.ps1 -ListVersions  # one request: the signed releases with API level, game version and changes
.\install.ps1 -Version 1.5.0 # install a specific signed release; -Update returns to the newest
.\install.ps1 -Rollback      # switch back to the previous version, kept on disk
```

In the menu, **Install an older version** does the same as `-Version`. Add `-DryRun` to any
command to see what it would do without writing anything.

## Uninstall

1. Run the one-line command and choose **Uninstall**. It removes CAPIE, its shortcuts and the
   local CAPIE switch mod, and puts your Steam launch options back as they were. Nothing in
   the game folder needs repairing. With the proxy method it removes only its own
   `version.dll`. The setup log `bootstrap.log` stays, unless you also answer yes to deleting
   the log and the Steam config backups.
2. Unsubscribe from the CAPIE mod on the Workshop if you no longer need it.

With the downloaded script, the same is `.\install.ps1 -Uninstall`, and `-Uninstall -Purge`
also deletes the log and the backups.

What a mod built on CAPIE stored in your saves stays there. How a save looks without CAPIE
depends on that mod. Try it on a copy first.
