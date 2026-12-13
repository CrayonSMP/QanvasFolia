<p align="center">
  <h1 align="center">🎨 Qanvas 🎨</h1>
</p>

<p align="center">
  <img src="https://badgen.now.sh/badge/minecraft%20version/26.3/blue" alt="Minecraft Version" />
  <img src="https://badgen.now.sh/badge/based%20on/Folia/green" alt="Based on Folia" />
</p>

---

**Qanvas** is a fork of [Folia](https://github.com/PaperMC/Folia) (regionised multithreading on top of Paper) for CrayonSMP.

> Folia only loads plugins that are explicitly marked with `folia-supported: true`.

### 🛠️ Building

Requires JDK 25.

```
./gradlew applyAllPatches      # apply Folia's + Qanvas' patches
./gradlew build
./gradlew createPaperclipJar   # -> qanvas-server/build/libs/qanvas-paperclip-*.jar
```

### 🧩 Layout

| Path | What lives there |
| --- | --- |
| `qanvas-api/`, `qanvas-server/` | Qanvas sources (Kotlin/Java) and build files |
| `qanvas-server/minecraft-patches/features/` | patches to Minecraft sources, `0001`-`0011` are Folia's, `0012+` are Qanvas' |
| `qanvas-server/paper-patches/features/` | patches to Paper's server sources, `0001`-`0006` are Folia's, `0007+` are Qanvas' |
| `qanvas-api/paper-patches/features/` | patches to Paper's API, `0001`-`0004` are Folia's |

Edit the sources in `qanvas-server/src/minecraft` / `paper-server` / `paper-api`, commit there, then run
`./rb.sh` (or `rb.bat`) to turn the commits back into patch files. Qanvas patches must keep their numbers
**after** Folia's, so they are applied last.

### 🔄 Updating Folia

```
git remote add upstream https://github.com/PaperMC/Folia.git
git fetch upstream
git merge upstream/ver/26.3.x     # also updates the pinned Paper commit (paperRef)
./gradlew applyAllPatches
```

### 📋 Roadmap (Probably)
- [x] Pick a cool name and a palette emoji 🎨
- [x] Create a badge for Minecraft 26.3
- [x] Rename it from SparklyPaper to Qanvas
- [x] Switch the base from Paper to Folia
- [ ] Write the actual server software
- [ ] Pretend we didn't procrastinate on step 5
