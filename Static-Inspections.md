## About

Static inspections are inspections that run before the server starts. These are used by Keiko to analyze your plugins' bytecode and reveal any vulnerable, unsafe, suspicious, or malicious parts before anything bad happens.


## Result types

After inspecting a plugin, each of Keiko's enabled static analyses emits a list of results.

| Result type | Description
| :--- | :---
| `clean` | Keiko believes that the analyzed code is absolutely clean.
| `vulnerable` | Keiko detected code that may be unsafe to use, or that may create vulnerabilities on your server.
| `suspicious` | Keiko detected code that may theoretically damage your server or steal your data (if used in that way).
| `malicious` | Keiko detected code that is usually used to damage servers or steal data.


## Configuration

All static inspections' settings are placed inside `config/inspections.yml`.


## Countermeasures

Countermeasures are actions that Keiko executes when facing a result of one of the types listed in the table above. You may make Keiko just warn when it detects vulnerable code, but abort server startup when it detects malware. Countermeasures are configured inside the `countermeasures` section of each individual static inspection. If a countermeasure is missing for some of the result types, then `always ignore` is inferred.

| Countermeasure name | Description
| :--- | :---
| `always ignore` | Keiko will only print a warning, but will not abort server startup. **[default]**
| `always abort` | Keiko will print a warning *and* abort server startup.


## Exclusions

If you trust a certain plugin or its part, but Keiko reports it as malicious, it is recommended to exclude this plugin (or only its trusted part(s), which is much more secure) from certain static inspections. To do so, add an appropriate filter in the `exclusions` list.

| Filter syntax | Example | Description | Notes
| :--- | :--- | :--- | :---
| `FILE=<absolute path to file>` | `FILE={plugins_folder}/ProtocolLib.jar` | Filters file with name `ProtocolLib.jar` inside your `plugins/` folder. | This is usually unsafe, since other plugins' files can easily be renamed to `ProtocolLib.jar` as well, and thus bypass Keiko's checks.
| `PLUGIN=<plugin name>` | `PLUGIN=ProtocolLib` | Filters Bukkit/Bungee plugin with name `ProtocolLib` (as defined in its `plugin.yml`). | Safer than filtering the file, but excludes too much. A plugin you trust and exclude fully may add new, malicious functionality in the future, which will bypass Keiko's checks.
| `SOURCE=<fully qualified class name (fqcn)>` | `SOURCE=my.cool.PluginName` | Filters all code in class ("a big part of code") whose fully qualified name (that is, package ("folder") name + class name) is `my.cool.PluginName`. | Safer than the two previous types of filters, but still too broad. New, unexpected functionality may still be added inside excluded classes.
| `SOURCE=fqcn#methodName` | `SOURCE=my.cool.PluginName#onEnable` | Filters code in all methods ("a small part of code") with name `onEnable` that belong to class whose fully qualified name is `my.cool.PluginName`. | Although still not ideal, this is the most "specific" and safe version. You only exclude a small trusted part of code, rather than a whole big part which may easily change.


```yaml
  natives_loader:
    enabled: true
    overwrite_countermeasures: ''
    exclusions:
      - "/home/german/minecraft/survival-2/plugins/DontCheckForNatives-1.jar"
      - "/home/german/minecraft/survival-2/plugins/DontCheckForNatives-2.jar"
      # Or using placeholder:
      - "{plugins_folder}/DontCheckForNatives-3.jar"
```