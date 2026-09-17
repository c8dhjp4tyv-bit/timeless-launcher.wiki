# Modrinth

Modrinth needs no API key, so it works out of the box.

Search is filtered to the instance's Minecraft version and loader. Categories are
ANDed: ticking a second category narrows the results rather than widening them.
Loaders are ORed, because a mod is built against one loader.

An optional personal access token can be set under [Services](APIs) for higher
rate limits; it is not required.
