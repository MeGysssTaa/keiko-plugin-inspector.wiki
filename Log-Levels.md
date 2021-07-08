## About

Some information displayed in the console is more important than the other. To group messages by importance, most loggers, including the one in Keiko, use *levels of logging*. More important and rare messages are usually displayed with higher log levels (such as warnings and errors), and some are usually not shown to the user at all by default (such as debug). In Keiko, you can customize the level of logging displayed in console and written in log files separately. Use [the `global.yml` configuration](https://github.com/MeGysssTaa/keiko-plugin-inspector/blob/master/src/main/resources/config/global.yml) for that:

```yaml
log_level:
  console: info
  file: debug
```

Above is the default configuration. It means that the minimum level of logging ("importance") a message must have to be displayed in your server console is `info`. This means that anything that has a higher priority than `info`, for example, `warning` and `error` messages, will be displayed in console as well. On the other hand, `debug` messages will *not* show up in your server console, but will still be written to the log file (due to the `file: debug` option). You can disable logging completely by setting both log levels to `off`, but this is not recommended.


## Table of log levels in Keiko

Levels are listed in order of "importance" (priority), ascending.

| Log level | Description
| :--- | :---
| `debug` | Debug messages help fight bugs and issues, or learn more about why Keiko acted in a particular way and not in another. These are displayed very often.
| `info` | Informational messages are generally displayed rarely, and usually tell you the current state of Keiko (usually they inform about what is Keiko doing at the moment, but, unlike debug messages, it only does so when Keiko switches big/major states, such as *static inspections -> proxy startup*).
| `warning` | Important messages that usually require your attention. In most cases, you *can* affect what such messages report (by fixing the issue they warn you about).
| `error` | Usually, error messages should be reported to the developers of Keiko. Most often you cannot fix the issues they report yourself. But make sure to read them — they may contain useful resolution tips.
| `user_input_request` | These messages request you to enter something in console to proceed (for example, *"yes"* or *"no"*). Ignoring these messages will almost always result in Keiko being stuck and waiting endlessly.
| `off` | Disable logging (no messages will be shown or written, even the most important ones will be skipped).
