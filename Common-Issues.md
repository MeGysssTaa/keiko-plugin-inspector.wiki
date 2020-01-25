### (1) My server does not start. It just shows `killed`.

The explanation to this can be found in Keiko's main configuration file, `.../plugins/Keiko/config/global.yml`:

```yaml
# When Keiko encounters a critical issue that could be harmful to your server
# (e.g. detects malware on server's early boot), it will do its best to shut
# your server down as soon as possible to avoid it being damaged. The most
# efficient way of shutting down is so-called "rage quit" - "pkill -9 <pid>".
#
# Do you allow Keiko to perform rage quits in special/extreme cases?
# If you will forbid it to, then Bukkit#shutdown() will be used instead,
# which is often pretty slow and still lets the installed plugins enable.
#
# NOTE #1: this feature may not work properly on some certain servers, since
#          process ID retrieval is difficult to implement for Java 8 properly.
#
# NOTE #2: this feature may cause Keiko to stop the server before logging any
#          information in server console, which may sometimes look like the
#          server is getting crashed for no reason. If you're experiencing
#          this kind of issue make sure to check Keiko logs, which are located
#          in '.../plugins/Keiko/logs/YYYY-MM-dd.log' files (log name = current date).
allow_keiko_rage_quit: true
```

**WARNING:** do **not** just disable this setting — instead, check Keiko logs (`.../plugins/Keiko/logs/`) — there you'll find out **why** Keiko shuts your server down. Usually, this happens when Keiko detects an infected plugin or a plugin that **may** be **potentially** harmful to your server.

> If you're in doubt, make sure to [contact me in Discord](https://discord.gg/QWHzCXX).
