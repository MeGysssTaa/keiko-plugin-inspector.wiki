## About

Not all builds of Keiko are designed for use in production (on live servers). In fact, *most* of them are very unstable and are only published in hope that some people would like to contribute to the project and help its development by finding and reporting issues. 


## Version string format

Keiko follows [semantic versioning](https://semver.org/). Version numbers (strings) that look like `x.y.z` (for example, `1.2.3`), without a *suffix*, are **release** builds, or just **releases**. All other types of versions are suffixed like `x.y.z-type` (for example, `4.0.0-dev`).


## Version types table

Sorted by "readiness/stability", ascending.

| Type | Where to download | Description
| :--- | :--- | :---
| **dev** | [GitHub CI](https://github.com/MeGysssTaa/keiko-plugin-inspector/actions) | Published automatically by a GitHub Workflows CI (continuous integration) script on each *git **push***. Basically, whenever a change is made to the Keiko's source code, a **dev** build is published. Using these versions is very risky. They are not even guaranteed to run! However, if you really want to help Keiko become greater, these builds are for you. Watch out for bugs, and report them so that they are fixed as soon as possible!


