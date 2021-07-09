## About

Not all builds of Keiko are designed for use in production (on live servers). In fact, *most* of them are very unstable and are only published in hope that some people would like to contribute to the project and help its development by finding and reporting issues. 


## Version string format

Keiko follows [semantic versioning](https://semver.org/). Version numbers (strings) that look like `x.y.z` (for example, `1.2.3`), without a *suffix*, are **release** builds, or just **releases**. All other types of versions are suffixed like `x.y.z-type` (for example, `4.0.0-dev`).


## Version types table

Sorted by "readiness/stability", ascending.

| Type | Where to download | Description
| :--- | :--- | :---
| **dev** | [GitHub CI](https://github.com/MeGysssTaa/keiko-plugin-inspector/actions) | Published automatically by a GitHub Workflows CI (continuous integration) script on each *git **push***. Basically, whenever a change is made to the Keiko's source code, a **dev** build is published. Using these versions is very risky. They are not even guaranteed to run! However, if you really want to help Keiko become greater, these builds are for you. Watch out for bugs, and report them so that they are fixed as soon as possible!
| **pre** | [GitHub CI](https://github.com/MeGysssTaa/keiko-plugin-inspector/actions) / [GitHub Releases](https://github.com/MeGysssTaa/keiko-plugin-inspector/releases) / [SpigotMC](https://www.spigotmc.org/resources/66278/) | **Pre-release** builds are closer to **release** builds than to **dev** builds. They are usually well-tested by the maintainer(s)/developer(s) of Keiko, and are almost ready to be used in production, but still require more feedback from other server owners. If you enjoy living on the edge of safety, choose these builds.
| **release** | [GitHub CI](https://github.com/MeGysssTaa/keiko-plugin-inspector/actions) / [GitHub Releases](https://github.com/MeGysssTaa/keiko-plugin-inspector/releases) / [SpigotMC](https://www.spigotmc.org/resources/66278/) | **Releases** are the most stable builds, usually deeply tested by many people. It is unlikely that you'll encounter a serious bug in a **release** version of Keiko (for rare exceptions). Real (production) servers are advised to use these builds over all others.


Please note that if there are two or more builds with the same version number, then their novelty is tied to their build type. For example, version `4.0.0-pre` is considered *newer* than version `4.0.0-dev`, but *older* than version `4.0.0` (which is equivalent to `4.0.0-release`). Keep this in mind when updating!
