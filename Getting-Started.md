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




## Static inspections

