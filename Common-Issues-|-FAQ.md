## Some of the most common troubles users experience with Keiko
* ***(1) "[My server does not start. It just shows 'killed.'](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Common-Issues-%7C-FAQ#1-my-server-does-not-start-it-just-shows-killed)"***
* ***(2) "["JVM security manager is already set" error on BungeeCord.](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Common-Issues-%7C-FAQ#2jvm-security-manager-is-already-set-error-on-bungeecord)"***

***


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


***


### (2)"JVM security manager is already set" error on BungeeCord.

If you're running Keiko on Bungee, you will likely see this error: `JVM security manager is already set`. This is because Bungee has got its own security manager as well. The security manager Keiko provides you **does the same stuff, but even much, much more, and also it is fully configurable** ([see DAC wiki](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Domain-Access-Control)). There are two solutions in this case:

**(a) If you're able to modify your Bungee** *(you can change its code):* open class `net.md_5.bungee.BungeeCord` and find this line (using Ctrl+F / editor search):

```java
System.setSecurityManager( new BungeeSecurityManager() );
```

Then just comment it out:

```java
//System.setSecurityManager( new BungeeSecurityManager() );
```

Now just rebuild this Keiko-compatible Bungee with your changes and use it instead of the old one.

**(b) If you're unable to modify your Bungee** *(you cannot change its code because you're not familiar with programming at all, and you haven't got a developer working for you):* at the moment, we can't do anything in this case. It will be impossible for Keiko to restrict plugins' activity at runtime, neither will Keiko's runtime behavior checks work. The only thing Keiko will be able to do is to run **static inspections** on BungeeCord startup to find potentially malicious code in plugins on your Bungee.

> **NOTE:** this kind of issue only happens on Bungee. That is, even if you cannot modify your Bungee to make it compatible with [Keiko Domain Access Control](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Domain-Access-Control), you can still install Keiko on all your **child** (Bukkit/Spigot) servers — Keiko will work fine there, although the Bungee itself will be secured less.