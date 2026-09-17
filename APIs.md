# Services

Reached from **Settings → Services**. This is where you supply the credentials the
launcher does not ship, and where you can point the launcher at different servers.

## API keys

- **Microsoft Authentication** — the Azure application (client) ID used for
  Minecraft login. Empty by default. Until you register your own application and
  paste its client ID here, the launcher reports that it cannot do Microsoft
  authentication and the Accounts page will not offer that login.
- **CurseForge** — a CurseForge API key. Empty by default; CurseForge's terms
  require a derivative work to use its own key. Without one, CurseForge browsing
  and downloads stay disabled.
- **Modrinth** — an optional personal access token. Modrinth works fine without
  it; a token is only useful for higher rate limits or private content.

## Servers

- **Metadata Server** — where the launcher fetches Minecraft, Forge, Fabric and
  Quilt version data. Defaults to `meta.prismlauncher.org`.
- **Assets Server** — where Minecraft's own assets are fetched from.
- **Legacy FML Libraries Server** — extra libraries needed only by Forge on
  Minecraft 1.5.2 and older.
- **Refresh on launch** — re-checks metadata every time the launcher starts.

## Other

- **Paste Service** — service and base URL used by the "upload log" button.
- **User Agent** — the identification the launcher sends with HTTP requests.
- **Enable fallback to Modrinth for blocked mods** — when a CurseForge project
  forbids third-party downloads, try to find the same file on Modrinth instead.
