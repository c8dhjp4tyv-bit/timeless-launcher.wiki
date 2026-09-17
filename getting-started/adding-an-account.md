# Accounts

Reached from **Settings → Accounts**, or the account button in the toolbar.

You need a Microsoft account that owns Minecraft: Java Edition. Accounts are
stored in `accounts.json` in the data folder.

## Microsoft login needs a client ID first

This fork does not ship an Azure application ID, because that credential belongs
to the project that registered it. Until you register your own application in the
Microsoft Identity Platform and paste its client ID into
[Services → Microsoft Authentication](APIs), the launcher reports that it cannot
do Microsoft authentication and this page will not offer that login.

## Offline accounts

An offline account lets you start the game without logging in. It cannot join
online-mode servers and cannot use your skin. The launcher requires at least one
real account to have existed before offering offline mode.
