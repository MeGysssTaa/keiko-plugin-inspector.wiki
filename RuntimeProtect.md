## About

**RuntimeProtect** is a big part of Keiko that's made up of modules whose purpose is to protect your server while it is running ("at run-time"). Sometimes, RuntimeProtect modules duplicate Keiko's [static inspections](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Static-Inspections), checking basically the same behavior, but at run-time. But in most cases, RuntimeProtect is more powerful, and, when properly configured, can let you relax almost completely.


## Modules

RuntimeProtect consists of the following modules:

* [**Domain Access Control (DAC)**](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Domain-Access-Control) — controls plugins' run-time permissions;
* [**Keiko Megane**](https://github.com/MeGysssTaa/keiko-plugin-inspector/wiki/Keiko-Megane) — monitors plugins' behavior to detect potential threats at run-time.


## Configuration

All RuntimeProtect modules have their own sections inside [the `runtimeprotect.yml` config file](https://github.com/MeGysssTaa/keiko-plugin-inspector/blob/master/src/main/resources/config/runtimeprotect.yml).
