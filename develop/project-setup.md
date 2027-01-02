---
outline: deep
---

# Development Project Setup
First of, it is recommended to develop under Linux / macOS. 
Windows can also be used, but some tools may not work properly.

Arcade Party 2 is a server-side mod that runs via the [Fabric mod loader](https://fabricmc.net/).
Every tutorial about modding with Fabric is also applicable to Arcade Party 2, but remember that no client-side libraries are available.
If you want to read about modding with Fabric you can read the [Fabric Wiki](https://wiki.fabricmc.net/tutorial:start#creating_your_first_mod) and the [Fabric Documentation](https://docs.fabricmc.net/develop/).

## Prerequisites
- [IntelliJ IDEA](https://www.jetbrains.com/idea/) / other Editor - to develop Kotlin and Java. The community edition, which is open source and free, suffices. Other editors may also be used, but IntelliJ is strongly recommended.
- Java 25 - to compile and run arcade-party-2. Install it using your package manager or use the IntelliJ IDEA Java downloader
- [Python 3](https://www.python.org/) (optional) - to execute helper scripts
- [Docker](https://www.docker.com/) (optional) - if you want to run production images as contains

## Git setup
1. Create a fork of the project on GitHub

2. Clone your fork to your machine (execute in `~/src` or similar):

```bash
git clone git@github.com:<your GitHub user>/arcade-party-2.git
```

3. Open the project directory (`~/src/arcade-party-2` or similar) in IntelliJ.

## Nix flake (optional)
The repository ships a [Nix](https://nixos.org/) flake that provides a reproducible development shell with the required tooling (JDK 25 and Python 3), so you don't have to install them manually. This requires Nix with the `nix-command` and `flakes` features enabled.

From the project directory, enter the development shell:

```bash
nix develop
```

This gives you a shell with JDK 25 and a Python virtual environment for the [helper scripts](/develop/developing-minigames/minigame-setup-script.md).

If you use [nix-direnv](https://github.com/nix-community/nix-direnv), the shell can be loaded automatically whenever you enter the project directory. Copy the bundled example config and approve it once with:

```bash
cp .envrc.example .envrc
direnv allow
```

## IntelliJ Setup
Upon opening the project in IntelliJ for the first time, wait for the Gradle import to finish.

Next, make sure that you use Java 25 as SDK inside `File > Project Structure > Project Settings > Project`.
If you don't have Java 25 installed yet, IntelliJ can download it for you.
When asked about the vendor, pretty much any vendor is fine, but Eclipse Temurin is a solid choice.

### Minecraft Development Plugin
There is an awesome plugin for IntelliJ that helps a lot with developing Minecraft.
It is called [Minecraft Development](https://plugins.jetbrains.com/plugin/8327-minecraft-development) and can be installed within IntelliJ under `Settings > Plugins > Marketplace`.

Once you installed the plugin, restart the IDE and reopen the project.

## Starting a dev server
If everything went well, you can now start the "Minecraft Server" run configuration in the upper right of IntelliJ IDEA.

For more ways to run the server, including headless from a terminal with Gradle, see [Running the server](/develop/running-the-server.md). To run a production-like server in a container, see [Running with Docker](/develop/running-with-docker.md).

Please keep in mind, that an error may occur in the console if you don't have the necessary access to the LCLPNetwork endpoints.
To request access, message a project member directly.

### Missing run configuration or error icon
When the configuration is missing or has a red error indicator, try to sync the project in the Gradle tab on the right of the IDE and reopen the project.

If that didn't help, close the project completely, remove the `.idea/` folder using the command line:
```bash
rm -rf .idea/
```
Then, reopen the project, wait for the Gradle sync to complete and reopen the project one last time.
That should fix the run configuration most of the time.
