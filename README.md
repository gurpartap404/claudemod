# Claude Mod (Fabric)

A tiny beginner-friendly Fabric mod for Minecraft Java Edition 1.21.11.
It adds one command: `/claudemod`, which prints "This mod was created using Claude" in chat.

## Requirements
- JDK 21 (e.g. from https://adoptium.net)
- IntelliJ IDEA Community Edition (free) recommended

## Run it in-game (testing)
1. Open this folder in IntelliJ IDEA (File > Open, pick the folder, trust the Gradle project).
2. Wait for Gradle to finish syncing (first time downloads a lot; be patient).
3. Set the Project SDK to Java 25 if asked.
4. Run the `Minecraft Client` configuration (top-right dropdown), or in a terminal:
   - Windows: `gradlew.bat runClient`
   - Mac/Linux: `./gradlew runClient`
5. Create a world (cheats on) or join one, open chat and type `/claudemod`.

## Build a mod .jar to install
Run `gradlew build` (or `./gradlew build`). The jar is in `build/libs/` -
use the one WITHOUT `-sources` in its name. Put it in your `.minecraft/mods`
folder together with Fabric API (https://modrinth.com/mod/fabric-api) and Fabric Loader.

## Changing the message
Edit `src/main/java/com/example/claudemod/ClaudeMod.java` and change the text inside `Component.literal(...)`.
