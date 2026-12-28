# Prismia Luna

Phasor analysis of fluorescence microscopy images: FLIM and hyperspectral (lambda) stacks, with
lifetime fitting, FRET trajectories, clustering, component decomposition, statistics, publication
figures, reports and an AI assistant. Prismia Luna reads PTU, FBD, SDT, IFLI, FLIM LABS, SimFCS,
Zeiss CZI/LSM, OME-TIFF and TIFF files and keeps every step of an analysis in one project file
(`.pscope`).

**[Download the latest version](https://github.com/bruno-pannunzio/prismia-luna-releases/releases/latest)**

This repository holds the installers only.

## Install

| System | File to download | Then |
|---|---|---|
| macOS (Apple silicon) | `Prismia-Luna-<version>-arm64.dmg` | Drag the app to Applications |
| Windows | `Prismia-Luna-Setup-<version>.exe` | Run the installer |
| Ubuntu, Debian | `prismialuna_<version>_amd64.deb` | `sudo apt install ./prismialuna_<version>_amd64.deb` |
| Fedora, RHEL | `prismialuna-<version>.x86_64.rpm` | `sudo dnf install ./prismialuna-<version>.x86_64.rpm` |
| Other Linux | `Prismia-Luna-<version>.AppImage` | `chmod +x` it, then run it |

The installers are not signed yet:

- **macOS:** the first time, macOS blocks the app. Open **System Settings › Privacy & Security** and
  choose **Open Anyway**.
- **Windows:** if SmartScreen warns you, choose **More info**, then **Run anyway**.

## Licence key

The app needs a licence key to open. During beta testing keys are free: ask for one by opening an
issue.

1. Open Prismia Luna and copy the **machine code** from the licence screen.
2. [Open an issue](https://github.com/bruno-pannunzio/prismia-luna-releases/issues/new) titled "Licence request", with your name, organisation, intended use
   (academic or commercial) and the machine code.
3. You get your key as a reply to the issue. Accept the terms in the app, then paste the key.

Issues are public: anyone can read your request and the reply, so do not include anything you want
to keep private. A key works only on the computer whose machine code you sent. It is checked there,
with no account and no server.

## Help

The user manual and tutorials are in the app, under **Help › Documentation and Tutorials**. For
questions or problems, [open an issue](https://github.com/bruno-pannunzio/prismia-luna-releases/issues/new).

## Terms

**Releases made from now on** are under the [Prismia Beta Evaluation Licence](BETA-LICENSE.md): free during the beta, with a
licence key, for academic and commercial work. Copyright 2026 Bruno Pannunzio. All rights reserved.

**Downloads up to and including v0.2.0** remain under
[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), with the notice shipped in them.
