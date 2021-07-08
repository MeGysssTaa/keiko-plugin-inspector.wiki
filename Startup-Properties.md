## About

It would be more comfortable if some of Keiko's parameters were set through the command-line rather than through configuration files. Moreover, some particular parameters cannot be stored in configuration files at all. For this reason, Keiko provides a few *startup properties* which you may (but not required to) use. A startup property is a Java command-line argument that you pass before `-jar ...`. The syntax is:

* `-DparamName=value` for name-value pairs, or
* `-DbooleanParam` to just enable a specific boolean param (set it to `true`, if applicable).

Notice the `D` prefix before param names. **It is required!**


## Startup parameters list

| Key | Value | Description
| :--- | :--- | :---
| `keiko.workDir` | String — path to the directory | Specifies Keiko's working directory. This is the directory where Keiko stores all its files, such as configurations, logs, and caches. The default value is `"keiko"`. This means that by default (if you don't set this property explicitly), Keiko will use folder named `keiko` near the Keiko executable (in the same directory) as its working directory.
| `keiko.staticInspWarnsYes` | Boolean — `true` or `false` | If set, Keiko will automatically respond to itself with *"yes"* (if `true`) or *"no"* (if `false`) to the *"Proceed anyway?"* question asked by the [static analyses manager](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Static-Inspections) when non-critical warnings are detected.
| `keiko.notReleaseWarnYes` | Boolean — `true` or `false` | If set, Keiko will automatically respond to itself with *"yes"* (if `true`) or *"no"* (if `false`) to the *"Proceed anyway?"* question asked on startup when a [non-release version](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Version-Types) is detected.

