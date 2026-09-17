# Java

Reached from **Settings → Java**, and per instance from **Instance settings → Java**.

The page lists the Java installations the launcher knows about and lets you
**Download** a new one, **Remove** one it manages, or **Refresh** the list after
installing a JDK yourself.

Also here: the memory allocation given to Minecraft, the JVM arguments passed on
every launch, and the Java executable to use.

Minecraft is version-sensitive about Java. Modern versions need Java 17 or newer,
while old versions need Java 8. The automatic Java downloader picks a matching
runtime for you; on Linux and BSD it is off by default because a downloaded
runtime cannot be guaranteed to work on every distribution.

You can point the launcher at extra Java installations with the
`TIMELESSLAUNCHER_JAVA_PATHS` environment variable.

See also [the Java wizard](java-wizard).
