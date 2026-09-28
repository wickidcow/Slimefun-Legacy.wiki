<div align="center">

<img src="https://raw.githubusercontent.com/wickidcow/Slimefun-Legacy/master/docs/images/slimefun-legacy-logo.png" alt="Slimefun Legacy" width="180">

# Slimefun Legacy Wiki
### The classic Slimefun 4 knowledge base, maintained for modern Paper servers

**[Getting Started](https://github.com/wickidcow/Slimefun-Legacy/wiki/Getting-Started)** · **[Install](https://github.com/wickidcow/Slimefun-Legacy/wiki/Installing-Slimefun)** · **[Addons](https://github.com/wickidcow/Slimefun-Legacy/wiki/Addons)** · **[FAQ](https://github.com/wickidcow/Slimefun-Legacy/wiki/FAQ)** · **[Common Issues](https://github.com/wickidcow/Slimefun-Legacy/wiki/Common-Issues)** · **[Developers](https://github.com/wickidcow/Slimefun-Legacy/wiki/Developer-Guide)**

</div>

> [!IMPORTANT]
> **Slimefun Legacy is an unofficial, independently maintained downstream fork of Slimefun 4.** It is not an official release of the original Slimefun project, Slimefun United, or the SlimefunGuguProject.

Welcome to the Slimefun Legacy Wiki. This documentation keeps the familiar organization of the classic Slimefun 4 community wiki while updating the project-specific guidance for Slimefun Legacy, current Paper servers, the Enhanced Guide, compatibility tooling, production safeguards and diagnostics.

Legacy-maintained pages take precedence. Classic item and gameplay pages that have not needed a Legacy rewrite are inherited from the original community wiki at a pinned revision and are clearly attributed under the MIT license.

# Overview

* [What is Slimefun Legacy?](https://github.com/wickidcow/Slimefun-Legacy/wiki/Slimefun-in-a-Nutshell)
* [How to install Slimefun Legacy](https://github.com/wickidcow/Slimefun-Legacy/wiki/Installing-Slimefun)
  * [Server performance and optimization](https://github.com/wickidcow/Slimefun-Legacy/wiki/Server-Optimizations)
* [Addons for Slimefun Legacy](https://github.com/wickidcow/Slimefun-Legacy/wiki/Addons)
* [Getting Started](https://github.com/wickidcow/Slimefun-Legacy/wiki/Getting-Started)
* [Enhanced Guide](https://github.com/wickidcow/Slimefun-Legacy/wiki/Enhanced-Guide)
* [Permissions](https://github.com/wickidcow/Slimefun-Legacy/wiki/Permissions) & [Commands](https://github.com/wickidcow/Slimefun-Legacy/wiki/Commands)
* [Help us expand the Wiki](https://github.com/wickidcow/Slimefun-Legacy/wiki/Expanding-the-Wiki)
* [Frequently Asked Questions (FAQ)](https://github.com/wickidcow/Slimefun-Legacy/wiki/FAQ)
* [Common Issues](https://github.com/wickidcow/Slimefun-Legacy/wiki/Common-Issues)
* [Create or maintain an Addon](https://github.com/wickidcow/Slimefun-Legacy/wiki/Developer-Guide)

## Content / Item Categories

These category names intentionally follow the classic Slimefun 4 wiki so existing item links and player habits remain familiar.

* [Weapons](https://github.com/wickidcow/Slimefun-Legacy/wiki/Weapons)
* [Items](https://github.com/wickidcow/Slimefun-Legacy/wiki/Items)
* [Food](https://github.com/wickidcow/Slimefun-Legacy/wiki/Food)
* [Basic Machines](https://github.com/wickidcow/Slimefun-Legacy/wiki/Basic-Machines)
* [Resources](https://github.com/wickidcow/Slimefun-Legacy/wiki/Resources)
* [Tools](https://github.com/wickidcow/Slimefun-Legacy/wiki/Tools)
* [Armor](https://github.com/wickidcow/Slimefun-Legacy/wiki/Armor)
* [Magical Armor](https://github.com/wickidcow/Slimefun-Legacy/wiki/Magical-Armor)
* [Magical Items](https://github.com/wickidcow/Slimefun-Legacy/wiki/Magical-Items)
* [Magical Gadgets](https://github.com/wickidcow/Slimefun-Legacy/wiki/Magical-Gadgets)
* [Talismans](https://github.com/wickidcow/Slimefun-Legacy/wiki/Talismans)
* [Technical Components](https://github.com/wickidcow/Slimefun-Legacy/wiki/Technical-Components)
* [Miscellaneous](https://github.com/wickidcow/Slimefun-Legacy/wiki/Miscellaneous-Items)
* [Energy & Electricity](https://github.com/wickidcow/Slimefun-Legacy/wiki/Electric-Machines)
* [GPS](https://github.com/wickidcow/Slimefun-Legacy/wiki/GPS)
* [Technical Gadgets](https://github.com/wickidcow/Slimefun-Legacy/wiki/Technical-Gadgets)
* [Programmable Androids](https://github.com/wickidcow/Slimefun-Legacy/wiki/Androids)
* [Cargo Management](https://github.com/wickidcow/Slimefun-Legacy/wiki/Cargo-Management)
* [Seasonal Categories](https://github.com/wickidcow/Slimefun-Legacy/wiki/Seasonal-Categories)

## Slimefun Legacy guides

The following pages document areas where Legacy adds new maintenance, compatibility or administration behavior beyond the historical player wiki.

| Guide | What it covers |
| --- | --- |
| [Enhanced Guide](https://github.com/wickidcow/Slimefun-Legacy/wiki/Enhanced-Guide) | Search, bookmarks, recipe preparation and machine recipe browsing |
| [Research & Progression](https://github.com/wickidcow/Slimefun-Legacy/wiki/Research-and-Progression) | Research, XP and progression planning |
| [Energy Networks](https://github.com/wickidcow/Slimefun-Legacy/wiki/Energy-Networks) | Generation, storage, distribution and consumers |
| [Cargo Networks](https://github.com/wickidcow/Slimefun-Legacy/wiki/Cargo-Networks) | Item transport, channels and factory automation |
| [Factory Design Patterns](https://github.com/wickidcow/Slimefun-Legacy/wiki/Factory-Design-Patterns) | Reliable production-line layouts and debugging patterns |
| [Backpacks & Storage](https://github.com/wickidcow/Slimefun-Legacy/wiki/Backpacks-and-Storage) | Portable storage and Legacy safety behavior |
| [Installation & Upgrades](https://github.com/wickidcow/Slimefun-Legacy/wiki/Installation-and-Upgrades) | Backup-first deployment and migration guidance |
| [Server Owner Guide](https://github.com/wickidcow/Slimefun-Legacy/wiki/Server-Owner-Guide) | Production operation and maintenance |
| [Server Configuration](https://github.com/wickidcow/Slimefun-Legacy/wiki/Server-Configuration) | Important Legacy configuration choices |
| [Protection Plugins & Claims](https://github.com/wickidcow/Slimefun-Legacy/wiki/Protection-Plugins-and-Claims) | Protection integration and claim behavior |
| [Addon Ecosystem](https://github.com/wickidcow/Slimefun-Legacy/wiki/Addon-Ecosystem) | Installing and evaluating Slimefun addons |
| [Compatibility & Addons](https://github.com/wickidcow/Slimefun-Legacy/wiki/Compatibility-and-Addons) | Runtime and API compatibility expectations |
| [Doctor & Diagnostics](https://github.com/wickidcow/Slimefun-Legacy/wiki/Doctor-and-Diagnostics) | Recovery, dependency, runtime and integration diagnostics |
| [Troubleshooting](https://github.com/wickidcow/Slimefun-Legacy/wiki/Troubleshooting) | Structured problem diagnosis |
| [Bug Reporting](https://github.com/wickidcow/Slimefun-Legacy/wiki/Bug-Reporting) | Information needed for useful bug reports |

## Current platform target

Slimefun Legacy is maintained with **Paper 26.3 / Minecraft 26.3 on Java 25** as the primary API/support target. Paper/Purpur 26.2 and Paper/Purpur 1.21.11 remain backwards-compatibility lines. Folia remains an **experimental** secondary target, and every installed addon must also be Folia-safe.

For the exact current build, use the repository's Releases page rather than relying on a version number copied into documentation.

## Wiki accuracy

For recipes and item availability on a particular server, **the in-game Slimefun Guide is authoritative**. Server owners can disable content, configuration can alter behavior, and addons can add or modify categories.

Pages inherited from the historical Slimefun 4 wiki are reference material. If an inherited page conflicts with a Legacy-maintained page, current in-game behavior, or current Slimefun Legacy release notes, the Legacy-maintained source takes precedence.

## Credits and licensing

Slimefun Legacy exists because of years of work by the original Slimefun developers, addon authors, translators, testers, wiki contributors and server communities. Classic wiki material is reused from [Slimefun/Wiki](https://github.com/Slimefun/Wiki) under its MIT license. See [Upstream Wiki Attribution](https://github.com/wickidcow/Slimefun-Legacy/wiki/Upstream-Wiki-Attribution) and [Credits, Licensing & Support](https://github.com/wickidcow/Slimefun-Legacy/wiki/Credits-Licensing-and-Support).

> **NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
