# Building from Source

Requires JDK 25.

```
git clone https://github.com/CJH3139/SeedScout.git
cd SeedScout
./gradlew build
```

The jar is written to `build/libs`. On Windows, use `gradlew.bat build`.

The `main` branch targets Minecraft 26.2. The 1.21.11 version is on the `1.21.11` branch:

```
git checkout 1.21.11
./gradlew build
```

Run the tests with `./gradlew test`.
