# Conflict Alert

Conflict alert between two aircraft.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Conflict-Alert/releases/latest) · [Manual in PDF](manual/Conflict-Alert-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Conflict-Alert/total?label=downloads)

![Conflict Alert](images/conflict-alert.png)

## Install and use, in short

1. Download [`Conflict-Alert-Quick.exe`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRSTCA` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **Conflict Alert** warns when two aircraft lose, or are about to lose, separation.

### What it is for

- See at once which pair is at risk.
- Include VFR flights too.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Conflict-Alert/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Conflict-Alert-Quick.exe`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Conflict-Alert-Setup.exe`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Conflict-Alert.zip`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Conflict-Alert.dll`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Conflict-Alert-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Conflict Alert** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Conflict-Alert-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Conflict-Alert-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Conflict-Alert.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Lines of the settings

Only by hand. The quick way and the installer already add them.

This way TopSky plays a sound, also warns between aircraft that nobody controls and looks at the next 80 seconds.

| File | Where | What to type |
|---|---|---|
| `TopSkySettingsLocal.txt` (TopSky folder) | At the top | `STCA_AlertSound=1` `STCA_Uncontrolled=1` `STCA_UseCFL=0` `STCA_LinPred_PredictionTime=80` |

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Conflict-Alert.dll**.
3. Click **Conflict Alert** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Conflict-Alert-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Conflict-Alert-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Conflict Alert**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### Two aircraft in conflict

![Two aircraft in conflict](images/conflict-alert-numbered.png)

| No. | What it is |
|---|---|
| **1** | Bell above the callsign. |
| **2** | Red frame around the label. |
| **3** | Symbol, trail and label line in red. |
| **4** | Line showing where the aircraft is in 1 minute. |

### When it warns

| What you see | Meaning |
|---|---|
| **IFR / IFR, VFR / IFR** | Less than 1000 ft and 3 NM (5 NM above FL095), now or within the next 80 seconds. |
| **VFR / VFR** | Less than 500 ft and 1 NM, within the next 40 seconds. |

## Step by step

### When the alert appears

1. Look at the two aircraft in red.
2. Give the instruction that separates them.
3. The red goes away when the separation is back.

> [!WARNING]
> Without a flight plan, the aircraft counts as VFR. Those on the ground, landing or taking off do not count.

## Commands

| Command | What it does |
|---|---|
| `.LFRSTCA` | Switches the VFR part on or off. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Conflict-Alert/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Conflict-Alert
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
