# Launcher log

The launcher's own log, separate from the [Minecraft log](Minecraft-Logs). This is
the one to attach when the launcher itself misbehaves — a failed download, a
broken update, an instance that will not start.

Logs live in the `logs` folder of the data directory, rotated across a few files
with the newest first. The log records the version, build platform, data paths and
whether updates are enabled, which is usually the first thing needed on a bug
report.
