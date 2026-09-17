# Timeless Launcher

Timeless Launcher is a launcher for Minecraft that keeps every installation in its
own instance, with its own mods, worlds, resource packs, Java settings and launch
options. It is an independently branded fork of Prism Launcher and is not
affiliated with or endorsed by Prism Launcher, PolyMC, MultiMC or Microsoft.

These pages are the targets of the **Help** buttons inside the launcher — the
question-mark button on a settings page opens the page for that screen.

## Before you start

The launcher ships **without** third-party API credentials, because those keys
belong to the projects that registered them. Two features stay switched off until
you supply your own:

| Feature | What is missing | Where to put your own |
| --- | --- | --- |
| Microsoft / Minecraft login | Azure application (client) ID | [Services](APIs) → Microsoft Authentication |
| CurseForge browsing and downloads | CurseForge API key | [Services](APIs) → CurseForge |

Without a client ID the **Accounts** page will not offer a Microsoft login, and
without a CurseForge key the CurseForge browser stays disabled. Modrinth works
without any key.

Version metadata still comes from `meta.prismlauncher.org`, and legacy Forge
libraries from `files.prismlauncher.org`. These are data services rather than
branding; both are build-time settings and can be pointed at your own mirror.

## Migrating from another launcher

On first start the launcher offers to copy your data from Prism Launcher, then
PolyMC, then MultiMC, whichever it finds first. It copies — it does not move — so
the old installation is left untouched. Choosing "no" writes a marker file so you
are not asked again.

## Where things live

Instances, accounts, icons, themes and logs live in the launcher's data folder.
Set `TIMELESSLAUNCHER_DATA_DIR` to override it, or drop a `portable.txt` next to
the binary for a portable install.

## Reporting problems

Open an [issue](https://github.com/c8dhjp4tyv-bit/timeless-launcher/issues). Please attach the launcher log
([Launcher Logs](Launcher-Logs)) and, for crashes while playing, the instance log
([Minecraft Log](Minecraft-Logs)).
