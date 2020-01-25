## About

Some malicious plugins that can't bypass Keiko themselves may exploit Keiko's exclusions system (especially when it comes to Domain Access Control) and inject their malware in plugins that you trust by modifying their code silently. For example, if you allow plugin 'ProtocolLib' to delete all files on your machine, other plugins may modify its JAR and insert their malicious code in it, that will, for example, delete your whole server on behalf of 'ProtocolLib'.

Keiko provides a solution for this: it can compare the actual SHA-256 checksums of various specific plugins with the checksums that you listed below, and warn you and disable the server forcefully in case of mismatch. This is especially useful for servers who only use a few public plugins that update quite rarely.


## Setting up

First off, you should determine which plugins' integrity should be checked by Keiko. If you have only a few plugins in total, you can check them all. However, if your `plugins/` folder contains a lot of various JARs, you can usually just rely on Keiko's static and runtime inspections, because the activity of most of those plugins will be very limited by default (see [Keiko Domain Access Control](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Domain-Access-Control) for details).

**However, there are always exceptions.** For example, let's say you allowed plugin `'ProtocolLib'` to delete any file on your server in your `runtimeprotect.yml` config. *In that case, you'll really want that plugin to be secured from being modified — __otherwise, hackers can exploit it to harm your server.__*


### Getting the current checksums
Now that you have got a clear list of plugins that you want to check for integrity, open your server (VPS/VDS) terminal and [run keiko-tools](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Keiko-Tools). Now you need to obtain the **SHA-256 checksum** of every plugin you want to secure using the command `checksum <JAR_FILE_NAME>`

> **NOTE:** the argument to the `checksum` command is the **name of the JAR file** of the plugin, **NOT THE NAME OF THE PLUGIN ITSELF**. That is, even if the plugin itself is displayed as `"Reflex"` in `/plugins` command, but its file is named `Reflex-10.11.jar`, you have to specify the name of the file.

Example:

```
checksum Reflex-10.11.jar
```

The above command will display the SHA-256 checksum of plugin `Reflex`, whose file is `.../plugins/Reflex-10.11.jar`.


### Saving the checksums

After getting the checksums of plugins you want to secure, open Keiko's inspections config file: `.../plugins/Keiko/config/inspections.yml` and navigate to the `plugins_integrity` section. There you'll find an `expected_checksums` list which is already filled with two examples. All you need to do now is just insert the desired plugins with their checksums in this list.

> **NOTE:** here, in config, you specify the actual **NAMES OF THE PLUGINS**, not their file names, unlike in the keiko-tools program. That is, here you specify `ProtocolLib: checksum`, **not** `ProtocolLib.jar: checksum`!

Example:

```yaml
...
plugins_integrity:
...
  # Map of plugin names to the SHA-256 checksums that they must have.
  # You can obtain plugins' checksums using keiko-tools (see Wiki for details).
  # If a plugin is not in this list, Keiko will not check its integrity.
  expected_checksums:
    SamplePlugin1: 0123456789abcdef
    SamplePlugin2: AA223344556677FF
    Reflex: fd866b5bb540c950e4ce20953255c81fc37af1a0a4a63f197e9ef5de794397f6
    # ^ That's one of plugins I want to check for integrity in this example.
...
```

### What happens on integrity violation

If Keiko detects that one of the plugins listed in `plugins_integrity.expected_checksums` is modified (its code or resources have changed), it will send a warning in your server console, log it, and, by default, shut the server down forcefully to prevent the potential malware from running. You can change this behavior with this setting **(not recommended)**:

```yaml
  # Should Keiko shut the server down forcefully if it finds a mismatch in actual
  # and expected SHA-256 checksums in one of the plugins specified in the list below?
  #
  # (!) RECOMMENDED, because this will not allow malware to run in most cases.
  abort_server_startup: true
```

If Keiko detects an integrity violation, there are two cases: (a) you updated this plugin *(read below for details)*, and (b) this plugin has been artificially modified by another (possibly malicious) plugin — in this case, you should consider redownloading the plugin from **the official, trusted download source** and **recalculate its checksum** (using keiko-tools again, just like this is a new plugin).


### What if I update one of my plugins

Checksums always change on update. This means that after you've updated one of your plugins that is listed in `plugins_integrity.expected_checksums`, you have to recalculate its SHA-256 checksum using keiko-tools again (as described above) and insert the new checksum in inspections config (`inspections.yml`) in place of the old one.


This is why we recommend only turning this feature on for plugins that you update quite rarely — so that you don't have to update their checksums too often. **Usually** you'll only want to check the integrity of popular plugins that you grant many potentially dangerous permissions in [Domain Access Control](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Domain-Access-Control) or that you exclude from being analyzed by some [static inspections](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Static-Inspections).
