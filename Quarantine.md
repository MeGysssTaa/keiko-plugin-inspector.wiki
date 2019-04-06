## About

**Quarantine** is a special, usually hidden folder in Keiko (`Keiko/.quarantine/`) where potentially infected files are moved. Bukkit will not load such files as plugins, so unless you run them manually they cannot harm your server.


## How to quarantine a file

Files are quarantined by Keiko's static inspections' countermeasure **`MOVE_TO_QUARANTINE`**. [Take a look at this page for details.](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Static-Inspections#countermeasures)


## How to restore a file from quarantine

After being isolated, files can still be restored/recovered into their previous (original) location. Use **[keiko-tools](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Keiko-Tools)** for that: `qrestore <original file path>`, where `<original file path>` should be replaced with the original (non-quarantined) location (path) or name of the file you want to restore, **case-sensetive**.

For example, let's say there was a file `/home/german/minecraft/kitpvp-1/plugins/NotMalwareTrustMe.jar`. One day the file got quarantined. Several days later you want to get that file back for whatever reason. Then you just run **[keiko-tools](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Keiko-Tools)** and execute:

```
qrestore /home/german/minecraft/kitpvp-1/plugins/NotMalwareTrustMe.jar
```

> **NOTE:** `qrestore NotMalwareTrustMe.jar` may also **sometimes** work.

That's it.