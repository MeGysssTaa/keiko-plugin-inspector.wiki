> This guide will help you install and run Keiko. If you're looking for information on how to *use* Keiko instead, [see this guide](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Getting-Started).


### Warning: Keiko does not support MC 1.17+ at the moment. (But Keiko does support Java 16+.)


## What is Keiko

**Keiko is *not* a plugin.** Do *not* try to put it into your `plugins` folder — this will not work! Keiko is a *standalone application*, which means that it runs just like any other Java application: using `java -jar <path to keiko jar>`. Keiko acts as a *proxy*, or a *launcher* for the server/core JAR (Spigot/Paper/Bungee/whatever) you are used to. Basically, to start using Keiko, you just replace your server startup command so that you no longer launch the Minecraft server manually, but let Keiko do it. 

You can put Keiko JAR wherever you want, but to make things simple, it is recommended that you place it in the same directory where your server/core JAR is:

![](https://github.com/MeGysssTaa/keiko-plugin-inspector/raw/master/img/wiki/installation_keiko_jar.png)

In the picture above, the server/core JAR is `paper-1.8.8-443.jar`. In this case, this is the PaperSpigot server I'm used to running. This means that the startup command that I was running/putting in my startup script used to look somewhat like this:

```
java -jar paper-1.8.8-443.jar
```

Now to use Keiko, I replace it with:

```
java -jar keiko-plugin-inspector-4.0.0-dev-all.jar paper-1.8.8-443.jar
```

(note your Keiko JAR might have a different name/version than on the screenshot above).

So, to use Keiko as the *proxy/launcher* to your server JAR, just specify the target JAR as a program argument when running Keiko JAR.

![](https://github.com/MeGysssTaa/keiko-plugin-inspector/raw/master/img/wiki/installation_startup.png)

When you start your server this way — with Keiko — you are much more secure. This is why:
1. Keiko will inspect your plugins and report any vulnerabilities or suspicious code before letting such code run;
2. Keiko will analyze your current environment for potential security holes;
3. Keiko will hook special checks into your server that can protect your server from a variety of threats at run-time;
4. Keiko will ensure that all plugins that you run have not been tampered or infected.


### That's it! Just replace the command you use to run your server with `java -jar <path to keiko jar> <path to server jar>`, and use it every time to start your server. 

If you had used any Java/JVM arguments to start your server, you can just pass them to Keiko as well. For example, if your previous startup command looked like this:

```
java -Xms2G -Xmx2G -jar spigot-1.16.5.jar
```

Then, to use Keiko, replace it with:

```
java -Xms2G -Xmx2G -jar keiko.jar spigot-1.16.5.jar
```

Same for program arguments: if your command looked somewhat like:

```
java -jar spigot.jar nogui
```

Then, to use Keiko, replace it with:

```
java -jar keiko.jar spigot.jar nogui
```

(Keiko will pass all arguments after server file name as program arguments to the server.)

### Please note that file names cannot contain spaces!


## What's next

Now that you know how to *run* Keiko, it's time to learn how to *use* it! There's actually a lot you can configure, but before deep-diving into Keiko's settings, it is strongly advised to [**read the Getting Started guide**](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Getting-Started). And for anything not present in that guide — this Keiko Wiki is your friend.

