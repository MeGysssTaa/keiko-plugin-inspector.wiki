> This guide will help you set up and configure Keiko. If you're looking for information on how to *install and run* Keiko instead, [see this guide](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Installation-Instructions).




## Keiko's working directory

Keiko stores all its configuration files, logs, caches, and other data in its *working directory*. By default, Keiko chooses folder named `keiko` placed near the Keiko executable JAR as its working directory. So, if you installed Keiko JAR near your server JAR, then Keiko's work dir will be created in the same folder:

![](https://github.com/MeGysssTaa/keiko-plugin-inspector/raw/master/img/wiki/getstarted_work_dir.png)

You can change the location of this directory using [startup properties](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Startup-Properties), if you want to.

If you open Keiko's work dir in a file explorer, you'll see something similar to this inside it:

![](https://github.com/MeGysssTaa/keiko-plugin-inspector/raw/master/img/wiki/getstarted_work_dir_contents.png)

Let's walk through the most interesting stuff here quickly.


### Configurations

Keiko's behavior is extensively customizable. Settings are grouped in separate configuration files for easier navigation. All configurations are in the **YAML** format, so if you're already familiar with setting up Bukkit/Bungee plugins, then you will have an easy time setting up Keiko. All settings are well-commented inside the configuration files themselves, and most settings have a dedicated article on the wiki as well.

First of all, take a look at [*the `global.yml` configuration*](https://github.com/MeGysssTaa/keiko-plugin-inspector/blob/master/src/main/resources/config/global.yml) — its the easiest file to get started with. This config will allow you to customize the most generic parts of Keiko, such as the used [language (locale)](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Locales). We'll turn back to other configuration files a little bit later.


### Artifacts

In the `.artifacts` folder, Keiko stores temporary files that speed up startup. **Don't edit anything in this folder manually!** There is [a whole page on the wiki](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/The-%22.artifacts%22-Folder) dedicated to this folder if you're interested.


### Logs

Keiko creates log files in the `logs` folder, just like an ordinary Bukkit/Bungee server. But inside those, Keiko only stores *its own logs*. Your Minecraft server logs will still go to your server's old `logs` folder. Logs store a lot of useful information that you can then use for troubleshooting. 

Keiko automatically deletes old logs periodically, so don't worry — it won't take much place on your disk!


### License

The `LICENSE` file is just a verbatim copy of [Keiko's license](https://github.com/MeGysssTaa/keiko-plugin-inspector/blob/master/LICENSE). It's automatically created on each startup.




## Protection

Keiko offers several mechanisms to protect your server:

* ensuring that plugins' code is not tampered or infected;
* ensuring that plugins' code does not look suspicious;
* ensuring that plugins' behavior at run-time does not look suspicious;
* ensuring that plugins cannot just do anything they want at run-time by limiting their permissions (such as file and network access, and much more).

There's a dedicated page for each of these protection mechanisms on the wiki. Refer to the sidebar or pages list for more information.


### Scanned directories

Keiko treats all JAR-files in directories listed in its [`inspections.yml` configuration's](https://github.com/MeGysssTaa/keiko-plugin-inspector/blob/master/src/main/resources/config/inspections.yml) `scanned_directories` as plugins. By default, the list includes the traditional server's `plugins` folder (where you usually put all your plugins) and a few other common directories.

Certain plugins may be modular, and load extra code (add-ons/extensions/expansions/modules) from other JAR-files. First of all please note that Keiko will suspend these modular functions at run-time by default — you'll have to create special [DAC rules](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Domain-Access-Control) for these plugins' modules to work. After that, make sure to add all folders from which these plugins load their modules to the aforementioned `scanned_directories` list. This will make it possible for Keiko to protect you from potential malware in these modules as well.

An example of such plugin is **PlaceholderAPI**, which comes with an **"expansions"** system. Each expansion may run arbitrary Java code, and can harm your server. This is why it's important to add the path to the PlaceholderAPI's `expansions` folder in Keiko's `scanned_directories` list.

(Note: PlaceholderAPI's `expansions` folder is already listed in the default configuration for you.)


### Keiko says a plugin is suspicious! False positives?

There's a variety of ways Keiko can let you know if it believes a plugin looks suspicious. For example, it could abort your server startup saying a plugin contains "Force OP", or it could display an error at run-time reporting a plugin violates run-time security policies. 

The very first thing you should do in such situations is *read the warning displayed by Keiko **carefully***. Usually, Keiko's warnings are very detailed and help you understand what exactly happened and why.

After analyzing the warning ask yourself a question: *"How important is this warning? (Is it just some "potentially vulnerable" code, or is that almost certainly a backdoor/hack?) How much do I trust this plugin? What can I do?"*. Depending on how much you trust the reported plugin, and how severe Keiko's warning is, you should either delete the plugin or create a special *rule/exception* for it in the appropriate Keiko configuration so that Keiko knows you trust this plugin. This all is explained in detail on the appropriate pages of the wiki.

It's also recommended to inspect reported plugins manually, if possible (for example, using decompilers or [Keiko's built-in disassembler](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Keiko-Tools:-Code)) to see if the part of code reported by Keiko is actually malicious. If that's not possible (for example, if you're not a programmer, and cannot read Java code), you should probably contain the author of the reported plugin, show them the warning Keiko has shown to you, and ask them: *"Why does Keiko say your plugin OPs some players on join?", "Why does your plugin attempt to read my whole `plugins` directory?"*.


### Don't hesitate to ask!

If you have questions and want me to help, for example, to take a look at a plugin's code that Keiko reports as malicious, [join Keiko's Discord server](https://discord.gg/QWHzCXX), and I'll be glad to help!


### Keiko's intentions

Some may think Keiko will protect your server from any type of threat. **This is wrong.** Keiko will do its best to protect you from plugins that try to destroy your server or steal your data. However, Keiko will not protect you from so-called "crashers", "dupes", and other *Minecraft-specific* bugs and exploits. It isn't going to protect your server from cheaters either — only from *malicious plugins*. 


### Keiko's principles

Keiko does not contain "pure signature" checks. It attempts to have its analyses as broad/generic as possible. Keiko doesn't check if plugins are created by concrete authors or contain concrete methods. Instead, it checks for *behavior*, like *"this plugin sometimes may OP players on the server"* — Keiko doesn't care when, how, and for what.

On the one hand, this makes Keiko considerably difficult to bypass and makes it somewhat resistant to so-called [zero-day attacks](https://en.wikipedia.org/wiki/Zero-day_(computing)). On the other hand, this makes false positives sometimes impossible to avoid, which requires significant time and effort of the user to fix (using rules and exclusions).

**Much effort, but high reward!**




## Updating Keiko

By default, Keiko automatically downloads and installs new [release and pre-release](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Version-Types) versions when you run it. This means that as long as you have an Internet connection, you'll always be up to date, without having to bother updating manually. **It is strongly recommended to *read the change logs* for each update, though!**
