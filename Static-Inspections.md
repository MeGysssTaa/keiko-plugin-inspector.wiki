## About

"Static" inspections are inspections that run on server's early boot (startup), before any other plugins load. These are used by Keiko to analyze your plugins' bytecode and reveal any malicious parts before something bad happens.


## Countermeasures

By default, Keiko determines the appropriate countermeasures for each violation (malware detection) automatically based on its suspicion confidence, the level of danger of the detected threat, and other factors. Here is a complete list of all possible countermeasures Keiko can execute:

* **`WARN`** — Print a warning about the detected threat with details, e.g. *"JAR SimpleForceOP.jar is likely MALICIOUS (confidence: 100.0%)! Details: Static.ForceOp[detected OP-giving command invocation using dispatchCommand in method onChat declared in class xyz/some/fishy/project/ChatListener]. It is adviced that you delete it."*.
* **`ABORT_SERVER_STARTUP`** — Prevent server from continuing startup and shutdown forcibly, if possible. Used to prevent malicious plugins from being loaded/enabled. If the `allow_keiko_rage_quit` option of Keiko's **global configuration** is enabled, Keiko will attempt to kill the server process with `SIGKILL(9)`. This countermeasure expands **`WARN`**, and thus prints a warning prior to startup cancellation.
* **`MOVE_TO_QUARANTINE`** — Move the infected file to [Keiko's quarantine](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Quarantine). This countermeasure expands **`ABORT_SERVER_STARTUP`**, and thus prints a warning and aborts server startup after moving the potential threat to [quarantine](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Quarantine).


**You can overwrite** countermeasures for each particular inspection using the `overwrite_countermeasures` option. If value of this setting is empty, then Keiko will determine the appropriate countermeasures automatically. Example:


```yaml
  # ForceOP is usually referred to as code that gives specific player or a group of
  # players server operator (OP) permissions using Player#setOp or Bukkit commands ("/op").
  forceop:
    enabled: true
    overwrite_countermeasures: 'move to quarantine'
    exclusions: []
```

By default, Keiko prevents your server from starting up when it detects OP-giving code in one of plugins. The above configuration will also tell Keiko to move the infected file to [quarantine](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Quarantine).

> When parsing values under `overwrite_countermeasures`, Keiko automatically converts the value to upper-case and replaces all spaces with underscores. That is, `'move to quarantine'` will be treated the same way `'MOVE_TO_QUARANTINE'` would.


## Exclusions

Given a complete (absolute) path of certain files, you can exclude them from being analyzed by certain static inspections: just put them in `exclusions` of the needed analysis, like this:

> **NOTE:** you can also use placeholder `{plugins_folder}` to denote your server's plugins folder path, like in the third example below.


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