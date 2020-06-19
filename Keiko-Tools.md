## About

**keiko-tools** is a part of the distributed Keiko JAR file (`keiko-plugin-inspector-x.y.z.jar`) that allows you to manage certain parts of Keiko at any time with easy, even if your Minecraft server is not running. This is achieved by making the distributed JAR not only a plugin container, but also an **executable Java file** with traditional META-INF and MANIFEST.MF stuff.


> Keiko Tools can be safely ran and used **even if you server is already running**.


## Running

To run **keiko-tools**, just execute the Keiko plugin JAR just like an ordinary executable Java file: 

```bash
# (assuming you are running this command in your Minecraft server's root directory)
# Make sure to replace '1.0.0' with the version of Keiko you are using.
username mcserver $ java -jar plugins/keiko-plugin-inspector-1.0.0.jar
```

> **NOTE:** Keiko JAR must be installed in your server's `plugins/` folder to be executed. Otherwise an error will be displayed.


## Using

A welcome message will be displayed when you run the JAR if everything goes well (like it should), which will guide you through the **commands** keiko-tools has. Basically, keiko-tools is just a **"shell"** that interprets specific Keiko **commands** that allow you to interact with Keiko, e.g. restoring files from [quarantine](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Quarantine) and more.


You can make the commands list (help message) display at any time — just type `?` or `help`.


## Notes

Running **keiko-tools** is treated **almost like an ordinary server startup**. This means that:
* Keiko will check for updates when you run **keiko-tools**,
* Keiko will generate its working directory (`plugins/Keiko/`) if it did not exist yet and will install any missing configuration files,
* all **keiko-tools** logs will be saved just like ordinary Keiko logs (`plugins/Keiko/logs`), and
* Keiko will use the configurations and caches from its working directory (`plugins/Keiko/`) for standalone inspections (command **`inspect`**) and everything else.


## Exiting

To exit **keiko-tools**, just type command `exit` or hit **Ctrl+C** — both is fine.