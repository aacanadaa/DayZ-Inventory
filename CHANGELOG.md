# DayZ Inventory 2.1.0 — Item sizes (opt-in)

DayZ-style multi-cell item sizes in the main inventory (opt-in via `config/dayz_inventory.properties`), plus CI publishing improvements.

## New

- **Multi-cell item sizes (opt-in):** Items can occupy multiple grid cells in the main inventory (`GridLayout`, `ItemSizeRules`, `ItemSizes`), configured through `config/dayz_inventory.properties`.
- **CI & publishing:** Per-version publishing support, Gradle plugin caching across matrix jobs, and automatic release jar attachments.

---

# DayZ Inventory 2.0.0 — Forge 1.20.1 is back, the Curios and JEI buttons work, and a config file

**If you play Forge 1.20.1, this is the first new file for you since 1.4.3.** 1.20.1 Forge returns to
the build, and the CURIOS and JEI buttons that never worked there now do. Every version and loader
also gets a config file, status effects and vitals on the Survivor panel, sorting, Accessories and
Mouse Tweaks support, and a long list of fixes.

| Minecraft | Fabric | NeoForge | Forge |
| :--- | :---: | :---: | :---: |
| 1.20.1 | ✅ | — | ✅ |
| 1.20.2 – 1.20.5 | ✅ | — | — |
| 1.20.6 – 1.21.1 | ✅ | ✅ | ✅ |
| 1.21.2 | ✅ | ✅ | — |
| 1.21.3 – 1.21.11 | ✅ | ✅ | ✅ |
| 26.1 – 26.3 | ✅ | ✅ | — |

23 Minecraft versions, 54 files. Pick the one whose name matches both your Minecraft version and your
loader.

## New

- **Forge 1.20.1.** Built from the same sources as every other version, so it has all of the below.
  Any Forge 47.x build works.
- **A config file**, `config/dayz_inventory.properties`, created on first launch:
  - `autoPickup` — walk-over pickup, as in vanilla (default `false`: pick up through the Vicinity panel)
  - `openContainersInDayZScreen` — right-clicking a chest or barrel opens the DayZ screen (default `true`)
  - `vicinityRadius` — how far the Vicinity panel reaches, 1 to 8 blocks (default `3`)
  - `replaceInventoryScreen` — the inventory key opens the DayZ screen (default `true`)
  - `showStatusEffects`, `showVitals`, `dragAndDrop` — the new panels and drag-and-drop (default `true`)
- **Status effects** on the Survivor panel, as icons beside the player model. Hover one for its name,
  level and time left; it blinks in its last ten seconds.
- **Vitals**: health, food and thirst bars beside the armour slots, with exact values on hover.
  Thirst appears when **Tough As Nails**, **Thirst Was Taken** or **Dehydration** is installed.
- **Sorting.** A SORT button in the INVENTORY header merges partial stacks and sorts the main
  inventory (the hotbar is left alone). Open chests, barrels, shulker boxes, dispensers, droppers and
  hoppers get their own SORT button.
- **Accessories** support: an ACCESSORIES button on the Survivor panel, next to CURIOS and TRINKETS.
- **Mouse Tweaks** support. Its drags and scroll-wheel moves now work in the DayZ screen, including
  when the screen is scaled down to fit a small window.
- **Translations** for Chinese, French, Japanese and Korean.

## Fixed

- **The CURIOS button did nothing, or closed the inventory without opening Curios.** It now presses
  Curios' own "open" key mapping directly. The old way went through the game's key lookup, which
  skipped Curios' key while a screen was open.
- **The JEI / REI / EMI button did nothing.** It now asks the recipe viewer to show or hide its item
  list. Simulating its key could never work: all three read their keys from key events, and JEI's
  default binding needs Ctrl held as well.
- **Shift-click did nothing in the plain inventory.** It now moves items between the main inventory
  and the hotbar, and puts armour and shields into their empty slots.
- **Containers opened from the Vicinity panel accepted anything in any slot** — any item in a furnace's
  fuel slot, or a shulker box inside a shulker box. Each container's own slot rules now apply.
- **The Vicinity panel opened locked containers and chests with a blocked lid**, and rolled loot
  without the player's luck. It now applies the same checks as right-clicking the block.
- **Armour with Curse of Binding could be taken off** outside creative mode.
- **Shift-clicking a ground item into a nearly full inventory deleted the rest of the stack.** The part
  that does not fit now stays on the ground.
- **Dragging a ground item into an empty armour slot put the whole stack there** (64 carved pumpkins
  on your head). Armour slots take one.
- **The crafting result briefly appeared in the first inventory slot** after every change to the grid.
- **Drag-and-drop between slots broke vanilla gestures**: shift-click followed by a small mouse move
  picked up a second item, and drag-to-split stopped working when it started on a full slot.
- **The Vicinity panel was cut off on small windows** (1.21.4 and later): its clip area was scaled
  twice whenever the screen was scaled down to fit.
- **Creative players could not pick items up at all**: the creative inventory has no Vicinity panel.
  They now keep vanilla pickup.
- **On a server without this mod, the inventory key did nothing** (Fabric). It now opens the vanilla
  inventory.
- **A "reference map could not be read" warning** was logged on every launch on NeoForge, Forge and
  26.x. The refmap is now only named where it exists.

## Under the hood

- Every Minecraft version builds in its own CI job, in parallel. The single job that built all 53
  files had started running out of disk space, which is why the last build of `main` failed.
- The version list lives in one place: `versions/<mc>/gradle.properties` says which loaders each
  version is built for, and the build and CI both read it.
- Toolchain updated (Gradle 9.9.2, Loom 1.19.4, ModDevGradle 2.0.149, ForgeGradle 7.0.41), and each
  version now builds against the newest Fabric API, NeoForge and Forge for it. The minimum loader
  versions you need have not changed, except that Forge 1.20.1 accepts any 47.x and Fabric Loader
  0.15 or newer is enough everywhere.
- Each file is about 150 KB instead of 950 KB: the mod icon was a 922×922 image.
- Modrinth and CurseForge now show only this release's notes on the version page, not the whole
  changelog.

---

# DayZ Inventory 1.8.2 — three faults the 1.8.1 test pass turned up

1.8.1 fixed the launch failures below. Testing that release found three more faults, all fixed here.

**If you play on Fabric below 26.1 (1.20.1–1.21.11), take this file: 1.8.1 crashes at launch there.**
Every one of those Fabric files stopped with `No refMap loaded` — the mixin configuration lost its
refmap reference. If you play on **1.21.6 through 1.21.11** (any loader), also take it: the inventory
was drawn at the wrong scale and the player preview was clipped.

## What was wrong

**1. Fabric below 26.1 crashed at launch: `No refMap loaded`.**

Below 26.1 Fabric runs on intermediary names, so the mixins are rewritten from official names at
build time through a refmap, and the mixin configs have to point at it. The `refmap` entry had been
removed in the 1.21.11 port on the belief that Loom remapped the annotations directly; it does not,
in this build's configuration, so every Fabric file from 1.20.1 to 1.21.11 failed at launch with:

```
@Inject annotation on onSetScreen could not find any targets matching 'setScreen'
in net/minecraft/class_310. No refMap loaded.
```

`dayz-inventory.refmap.json` was being generated and shipped the whole time — it was simply never
referenced. Both configs now name it. On NeoForge, Forge and 26.x, which run on official names and
ship no refmap, the name resolves to no file and Mixin falls back to its default (no-op) mapper,
which is what those loaders were already doing.

**2. 1.21.6–1.21.11 drew the panels at the wrong scale, behind the dim.**

1.21.6 moved `Screen#renderBackground` out of `Screen#render` and into `Screen#renderWithTooltip`,
which runs *before* the screen's `render`. This screen draws its panels with a virtual GUI scale: it
lays them out in a `width / scale` space and then scales the pose down to fit. Drawing them from
`renderBackground` put them *outside* that scale — laid out for the larger space but rendered at 1x,
which made them bigger than the screen — and the full-screen dim drawn later in `render` covered
them, which is the gray overlay.

The panels are now drawn from `render`, under the scale, on **1.21.6 and newer**, exactly as 26.x
already did. 1.20.2–1.21.5 and 1.20.1 are unaffected: on those, vanilla still calls
`renderBackground` inside `render`, so the panels stay inside the scale push.

**3. The Survivor player preview was cut in half on every version.**

The same virtual scale caused it. `renderEntityInInventoryFollowsMouse` scissors the preview box by
transforming it through the *current* pose, but submits the model from the box itself. Drawn under
the panel scale, the box was scissored a second time while the model was not, so the model landed in
the right place and was then clipped by a smaller, offset rectangle. The preview is now submitted at
the identity pose, which makes the two agree on every version.

No mod features changed.

---

# DayZ Inventory 1.8.1 — the 1.8.0 files could not load

**If you downloaded DayZ Inventory for Fabric from 1.8.0, it will not start. Replace it.** Every
Fabric file in 1.8.0 — all 23 of them — failed to load. A third fault, in the shared client code,
crashed 1.21.6–1.21.10 on **all three loaders**. This release fixes all three.

The mod itself is unchanged. This release is about making the files start.

## What was wrong

**1. The version requirements were written in a syntax Fabric cannot read.**

`fabric.mod.json` declared its dependencies as Maven ranges:

```json
"minecraft": "[1.21.5,1.21.6)",
"java": "[21,)"
```

That form is correct for the Forge and NeoForge metadata, which parse Maven ranges. Fabric does not:
its version parser has no bracket syntax, so it treated the whole string as one literal version name
and compared for equality. It could therefore only ever match itself. The game's complaint read like
the loader had lost its mind:

```
requires version [1.21.5,1.21.6) of 'Minecraft' (minecraft),
but only the wrong version is present: 1.21.5!
```

Fabric needs the comparison form — `>=1.21.5 <1.21.6`, and `>=21` for Java. This affected both
requirements on all 23 Fabric files. It was introduced in **1.7.1**, so the Fabric files in 1.7.1 and
1.7.2 could not load either.

**2. The client entrypoint was never built into the jar.**

`fabric.mod.json` told Fabric to run `DayZInventoryFabricClient` on startup, but that class was not
in the jar — on any version. It was kept in a separate `src/client/java` source root, and the build
only compiles Stonecutter's preprocessed copy of `src/main/java`. The root was added to the build
after Stonecutter had already been configured, so nothing ever compiled it. Fabric went looking for
an entrypoint that did not exist, and refused to start.

The class now lives alongside the rest of the Fabric code, where nothing can miss it.

**3. The virtual-Hands hover mixin crashed 1.21.6–1.21.10 — on all three loaders.**

The mixin that makes the Hands panel count as a hovered slot hooks the point where vanilla assigns
`hoveredSlot`. 1.21.6 split `renderContents` out of `render` and moved that assignment into it, but
the mixin kept targeting `render`. On 1.21.6 through 1.21.10 there was no matching injection point,
and because the mixin config sets `defaultRequire: 1`, that is a crash at launch rather than a
silent no-op. It affected Fabric, NeoForge **and** Forge — six Minecraft versions each, 18 files in
total. The target now switches at 1.21.6, verified against each version's real jar.

## Also in this release

- A regression check that resolves every loader entrypoint and every mixin config class against the
  built jar, so a missing class fails the audit rather than shipping.

---

# DayZ Inventory 1.8.0 — twenty-three Minecraft versions from one source tree

DayZ Inventory now ships for **23 Minecraft versions, from 1.20.1 to 26.3**, across Fabric, NeoForge
and Forge. That is 53 files, all built from one branch and one set of sources.

| Minecraft | Fabric | NeoForge | Forge |
| :--- | :---: | :---: | :---: |
| 1.20.1 – 1.20.4 | ✅ | — | — |
| 1.20.5 | ✅ | — | — |
| 1.20.6 | ✅ | ✅ | ✅ |
| 1.21 | ✅ | ✅ | ✅ |
| 1.21.1 | ✅ | ✅ | ✅ |
| 1.21.2 | ✅ | ✅ | — |
| 1.21.3 – 1.21.11 | ✅ | ✅ | ✅ |
| 26.1 – 26.3 | ✅ | ✅ | — |

Each download is labelled with its Minecraft version and its loader, so pick the file that matches
both. The mod itself is unchanged — this release is about reaching more versions.

## Fixed: opening a chest or barrel did not open the DayZ container view

The chest and barrel hooks were aimed at a method that only exists from **1.20.5** onward, on every
version. On 1.20.1–1.20.4 that method does not exist, so the hook silently missed and chests and
barrels fell back to their vanilla screens instead of opening in the DayZ UI. Both hooks now target
the right method for the version they are built for.

## Fixed: JEI and Curios never actually opened

The "open recipe viewer" and "open Curios" buttons could be drawn without doing anything. Three
separate causes, all fixed:

- The recipe-viewer button hardcoded `O`. JEI, REI and EMI each ship their own toggle keybind and
  players rebind it, so the button now reads the installed viewer's *own* binding and falls back to
  `O` only when it cannot find one.
- The simulated keypress flattened the key to a bare integer, which lost whether it was a keyboard
  or mouse binding. It now keeps the key type.
- Reading a `KeyMapping`'s bound key looked at the wrong field when the class layout differed. It now
  prefers the field that holds the live binding.
- Curios is a NeoForge/Forge mod, so on Fabric there is nothing to open. The button now opens the
  vanilla inventory instead of doing nothing.

## The versions that are not in the table

- **1.20.1 through 1.20.4 are Fabric only.** 1.20.1 predates NeoForge; NeoForge's 1.20.2 release
  still used an older networking API this mod does not carry; 1.20.3 never had a NeoForge release;
  and 1.20.4's networking API predates the payload system the mod uses. Forge 1.20.1 runs on names
  that would need a reobfuscation step the current toolchain does not have.
- **1.20.5 is Fabric only.** NeoForge's release for it is missing metadata the build needs, and
  Forge never published 1.20.5 at all.
- **1.21.2 has no Forge file** because Forge skipped that release.
- **The 26.x line has no Forge file.** NeoForge is the supported route there.

Otherwise Forge covers 1.20.6 through 1.21.11, and Fabric plus NeoForge cover every version from
1.20.6 up to 26.3.

## Under the hood

The repository is no longer one branch per Minecraft version. It is a single **Stonecutter** tree
where each version difference is marked inline, so a fix lands on every version at once instead of
being cherry-picked across branches. Publishing, the GitHub Actions matrix and the documentation were
rewritten around it.

Two things were also repaired along the way. Forge moved to a new event bus in 1.21.6, which needed
both new import paths and a differently-typed way of getting the mod's event bus — that is what
unlocked the 1.21.6–1.21.11 Forge files. And the Forge jars were missing from past GitHub releases:
they were published to Modrinth and CurseForge but never attached to the release page. That is fixed
here.

---

# DayZ Inventory 1.7.2 — the Fabric files were development jars; this fixes that

**If you downloaded DayZ Inventory for 1.21.1 or 1.21.11 on Fabric from the 1.7.1 release, replace
it with 1.7.2.** Those two files were Loom's *development* jar and will not work in a normal
game. Nothing else was affected: 26.2 on Fabric and every NeoForge and Forge file were correct, and
the jars attached to the GitHub releases were always correct.

The mod itself is unchanged.

## What went wrong

Below 26.1 Minecraft is obfuscated, and Loom splits the build in two:

- its `jar` task writes a **development** jar named `<...>-dev.jar`, compiled against official
  Mojang names, into `build/devlibs`;
- its `remapJar` task writes the **shippable** jar, remapped to intermediary names, into
  `build/libs`.

The publish configuration picked between them with `tasks.names.contains("remapJar")`, intending
"use `remapJar` when Loom provides one". But Loom registers `remapJar` from its own `afterEvaluate`,
which runs *after* the publish configuration is set up, so the check was always false and the
development jar was the one uploaded. Both Fabric nodes below 26.1 were affected; 26.2 has no remap
step at all, which is why it was fine.

The selection now uses the Minecraft version — the same condition `loom-back-compat` uses to choose
the Loom flavour — and the task is resolved after evaluation. A build-time check refuses to publish
anything whose name contains `-dev`, so a regression fails loudly instead of reaching users.

The matching Modrinth versions have been deleted. The two CurseForge files have to be removed from
the project dashboard by hand, because the upload token cannot delete files:

- `dayz-inventory-fabric-1.21.1-1.7.1+mc1.21.1-dev.jar`
- `dayz-inventory-fabric-1.21.11-1.7.1+mc1.21.11-dev.jar`

---

# DayZ Inventory 1.7.1 — the same build, actually on Modrinth and CurseForge

Same code as 1.7.0. This release exists because 1.7.0's automated publishing run stopped partway:
the CurseForge upload was rejected and, because Gradle aborts on the first failure, most of the
Modrinth uploads never ran either.

Two build bugs caused it, both fixed here:

- The token fallback did not work. `MODRINTH_TOKEN` / `CURSEFORGE_API_KEY` were read with
  `Provider.orElse`, which only falls back when a variable is *absent* — but CI forwards every
  accepted name, so the unset ones arrived as empty strings and shadowed
  `MODRINTH_TOKEN` / `CURSEFORGE_TOKEN`, which were both set. The lookup now ignores blank values.
- The published version number was the bare mod version, so every Minecraft version of the same
  release wanted the same number in the same Modrinth project. It is now `1.7.1+mc<version>`, which
  also matches the jar filenames.

`./gradlew publishModrinthAll` and `./gradlew publishCurseforgeAll` were added so one platform can
be re-run on its own, and the publish job can now be started by hand with a platform selector.

Nothing about the mod changed.

---

# DayZ Inventory 1.7.0 — Forge on 1.21.1, and the whole matrix publishes itself

**Forge support is back, on 1.21.1.** The unified build now produces **seven** jars from one source
tree: Fabric and NeoForge for 26.2, 1.21.11 and 1.21.1, plus Forge for 1.21.1.

Nothing about the inventory screen changed. The Vicinity grid, Proximity Scanner, 2x2 crafting, the
2.0x Hands slot, drag-to-equip and every optional integration behave exactly as before.

## What is available now

| Minecraft | Fabric | NeoForge | Forge | Java |
| :--- | :---: | :---: | :---: | :---: |
| 26.2 | ✅ | ✅ | — | 25 |
| 1.21.11 | ✅ | ✅ | — | 21 |
| 1.21.1 | ✅ | ✅ | ✅ | 21 |

Forge stopped at 1.20.x — the ecosystem moved to NeoForge — so 1.21.1 is the newest version Forge
can be built for at all.

## Why Forge needed real work

The Forge module was still the 1.20.1-era `SimpleChannel` / `NetworkRegistry` /
`registerMessage` stack, which no longer exists. It has been ported to the same typed-payload model
the Fabric and NeoForge modules use, against `net.minecraftforge` packages, and shares the same
`DayZInventoryPayload` and packet-dispatch code as the rest of the mod.

Building it took three attempts, which is worth writing down:

- **ForgeGradle 6** only supports Gradle 8, and the newer Minecraft targets need Gradle 9 for Loom.
- **ModDevGradle's `legacyforge`** asks for `net.minecraftforge:forge:<version>:universal-srg` — a
  classifier that only exists for the pre-1.20.2 SRG layout — so it cannot build 1.21.1 at all.
- **ForgeGradle 7** is the rewrite that runs on Gradle 9, and is what the module now uses.

Since Forge has run on official Mojang names since 1.20.2, there is no reobfuscation step and no
Searge refmap, exactly as on NeoForge.

## 1.20.1 is still on its own branch

1.20.1 predates the 1.20.5 networking rewrite — no custom payload records, and
`ExtendedScreenHandlerType` does not take an opening-data codec yet — so it needs a genuine source
port rather than a rebuild. It keeps shipping from the `1.20.1` branch, and the exact breakpoints
are documented in `docs/BUILDING.en.md` for whoever picks it up.

## Publishing

Every jar now goes up with its own Minecraft version and loader tags, read from the build rather than
typed per release, so nothing can be filed under the wrong game version. `./gradlew publishAll`
publishes the matrix; on a `v*` tag CI builds everything, attaches the jars to the GitHub Release and
publishes to both platforms.

Note that CurseForge routes every upload through human review and never returns a link, so a green
CurseForge run means *submitted*, not *live*.

---

# DayZ Inventory 1.6.0 — one source tree, three Minecraft versions

**The mod is unchanged. How it is built is not.**

Until now every Minecraft version lived on its own Git branch: `main` for 1.20.1, and `1.21.1`,
`1.21.11` and `26.2` alongside it. A bug fix had to be merged into each of them, and each merge had
to be built and tested on its own. This release replaces that with a single branch that builds
1.21.1, 1.21.11 and 26.2 for **both Fabric and NeoForge** from one source tree, and publishes all of
them automatically.

Nothing about the inventory screen changed. The Vicinity grid, Proximity Scanner, 2x2 crafting, the
2.0x Hands slot, drag-to-equip and every optional integration behave exactly as before.

## What this means for you

- **Download the same way.** The files on Modrinth and CurseForge are still one per Minecraft
  version and loader; the names now look like `dayz-inventory-fabric-26.2-1.6.0+mc26.2.jar`, with the
  Minecraft version spelled out.
- **1.20.1 is not gone.** The 1.20.1 files (Fabric and Forge) remain published and still work. They
  come from the older per-version build and are not part of the unified tree yet — see below.
- **Forge is not in the unified tree either.** Forge stopped at 1.20.x, so the only Forge targets
  ever were 1.20.1 and 1.21.1.

## How it is built now

[Stonecutter](https://stonecutter.kikugie.dev/) preprocesses one shared source tree for several
Minecraft versions, and the loader modules stay exactly as they were:

```
common/     loader-agnostic code, shared by every version
fabric/     Fabric entrypoints
neoforge/   NeoForge entrypoints
forge/      legacy Forge module (present, not built)
```

Version differences are marked inline with `//? if` comments, so a method whose signature changed
between 1.21.1 and 26.2 reads as one file with the two variants next to each other instead of as two
branches that drift apart. Renames that touch dozens of lines — `ResourceLocation` to `Identifier`,
`isClientSide` to `isClientSide()`, `GuiGraphics` to `GuiGraphicsExtractor` — are declared once in the
build and applied automatically.

| Minecraft | Fabric | NeoForge | Java |
| :--- | :---: | :---: | :---: |
| 26.2 | ✅ | ✅ | 25 |
| 1.21.11 | ✅ | ✅ | 21 |
| 1.21.1 | ✅ | ✅ | 21 |

```bash
./gradlew chiseledBuild          # every version × every loader
./gradlew :fabric:26.2:build     # one target
```

## Automated publishing

Every jar is now published with its own Minecraft version and loader tags, taken from
`versions/<mc>/gradle.properties` rather than typed per release, so an artifact can no longer go up
under the wrong game version. `./gradlew publishAll` releases the whole matrix; on a `v*` tag CI
builds everything, attaches the jars to the GitHub Release and publishes to both platforms.

Note that CurseForge routes every upload through human review: the API accepts the file and never
returns a link, so a green CurseForge run means *submitted*, not *live*.

## Still to come

1.20.1 and Forge are scaffolded but not ported. 1.20.1 predates the 1.20.5 networking rewrite, so it
has no custom payload records at all, and `forge/` still holds 1.20.1-era `SimpleChannel` code. The
breakpoints are written down in `docs/BUILDING.en.md` so the port is a matter of following the list.

---

# DayZ Inventory 1.5.0 — now on Minecraft 26.2

**DayZ Inventory is now available for Minecraft 26.2 on Fabric and NeoForge.**

The DayZ UI is unchanged — the Vicinity grid, Proximity Scanner, 2x2 crafting, the 2.0x Hands slot
and drag-to-equip all behave exactly as on 1.21.11, 1.21.1 and 1.20.1. This release is about reaching
the current Minecraft version, and it is the port the 1.4.0 notes said could not be a port.

## The rewrite the last release deferred

The 1.4.0 entry explained why the mod stopped at 1.21.11: Minecraft 26.1 was the first **unobfuscated**
release, and 26.x replaced the GUI rendering model, which made it "a rewrite of this mod's entire
custom screen rather than a port". That rewrite is this release.

Two changes account for almost all of it:

- **Minecraft is no longer obfuscated.** Mojang stopped publishing mappings at 26.1, so there is
  nothing to remap: no mappings, no refmaps, no remap step, no reobfuscation. The build got simpler
  rather than harder. Loom's plugin id moved to `net.fabricmc.fabric-loom`, the `mod*` dependency
  configurations are gone (plain `implementation` now), and `remapJar` no longer exists.
- **The GUI draws through a render-state pipeline.** `GuiGraphics` is gone, replaced by
  `GuiGraphicsExtractor`, and every `render*` method became `extract*`. Nothing draws immediately any
  more — each call records state that the game replays later.

One consequence is worth spelling out, because it is not obvious: a mixin whose target has been
renamed does not degrade, it **crashes**. This mod's client mixins are declared `required: true`, so
the redirect that swaps the vanilla inventory for the DayZ screen — which hooked
`Minecraft#setScreen` — would have failed at launch rather than quietly doing nothing.
`Minecraft#setScreen` was deleted in 26.2, so that hook moved to `Gui#setScreen`, which is where both
the E-key path and `setScreenAndShow` actually go.

## What changed

Internal only, but it explains the scale:

- **`renderBg` was removed outright.** `AbstractContainerScreen` no longer has that extension point,
  so the DayZ panel drawing became a private helper called from the screen's own render state.
- **`drawString` became `text`**, and **`ClickType` became `ContainerInput`**.
- **`Recipe#assemble` dropped its `RegistryAccess` argument**, which affected the 2x2 crafting result.
- **`imageWidth`/`imageHeight` are now `final`**, so the screen size goes through the constructor
  instead of being assigned in the subclass.
- **Fabric API restructured.** `fabric-screen-handler-api-v1` is now `fabric-menu-api-v1`
  (`ExtendedScreenHandlerFactory`/`ExtendedScreenHandlerType` became
  `ExtendedMenuProvider`/`ExtendedMenuType`), following Mojang's screen-handler → menu rename, and
  `PayloadTypeRegistry#playC2S` became `serverboundPlay`.
- **Fabric development runs now apply mixins.** The long-standing caveat that `:fabric:runClient`
  silently skips this mod's mixins was a consequence of the mapping/refmap mismatch, which no longer
  exists. On this branch the dev client shows the real screen.

## Java 25

**Minecraft 26.2 requires Java 25** (Mojang ship it as `java-runtime-epsilon`). The 1.21.x branches
stay on Java 21 and 1.20.1 on Java 17.

## NeoForge

The NeoForge module targets **26.2.x**, with dependency ranges updated to `neoforge [26.2,)` and
`minecraft [26.2,26.3)`. As before, NeoForge needs no refmap — it has run on official Mojang names
since 1.20.2.

Forge is not built on this line. The ecosystem moved to NeoForge past 1.20.x; the 1.20.1 branch still
ships Forge.

## Still on an older version?

Nothing changes for you. 1.20.1 (Fabric and Forge), 1.21.1 and 1.21.11 (Fabric and NeoForge) keep
being built and will keep receiving fixes — pick the download matching your Minecraft version.

---

# DayZ Inventory 1.4.0 — now on Minecraft 1.21.11

**DayZ Inventory is now available for Minecraft 1.21.11 on Fabric and NeoForge.**

The DayZ UI is unchanged — Vicinity grid, Proximity Scanner, 2x2 crafting, the 2.0x Hands slot and
drag-to-equip all behave exactly as on 1.20.1 and 1.21.1. This release brings the mod to 1.21.11,
which is the last Minecraft release before the game moved to year-based versioning.

## Why 1.21.11 and not 26.x

Minecraft 26.1 was the first **unobfuscated** release. Mojang stopped publishing mappings, which
retired Yarn entirely, and 26.x also replaced the GUI rendering model — `GuiGraphics` is gone,
replaced by a render-state extraction pipeline. That makes it a rewrite of this mod's entire custom
screen rather than a port, so 1.21.11 is the current target. 1.20.1 and 1.21.1 continue to be
maintained.

## What changed for 1.21.11

Internal only, but it explains the scale:

- **`ResourceLocation` was renamed to `Identifier`** by Mojang, which touches most of the codebase.
- **The GUI transform stack went 2D** — `GuiGraphics.pose()` is now a `Matrix3x2fStack`, so the
  scale/translate calls lost their z argument.
- **Mouse input uses event objects** now (`MouseButtonEvent`), so click, drag and release overrides
  take events rather than raw coordinates. Shift-click reads the modifier bits off the event.
- **Tooltips are deferred** — `renderTooltip` became `setTooltipForNextFrame`.
- **`InventoryScreen.renderEntityInInventory` was removed.** The Survivor panel's player model now
  uses the follows-mouse variant, which also does the rotation the old code performed by hand. Note
  the new call *queues* its render state instead of drawing immediately, so its coordinates must be
  in screen space rather than the scaled layout space.
- **The container render pipeline was split.** The background and the screen contents are now
  separate passes, which changed where the DayZ panels can be drawn from.
- **`KeyboardHandler#keyPress` was removed**, so the recipe-viewer toggle simulates a keybind click
  through `KeyMapping` instead of a raw key event.
- Several fields became private with accessors: `Level.isClientSide()`, `Inventory.getSelectedSlot()`.
- `InteractionResult.sidedSuccess` was replaced by explicit per-side constants.

## NeoForge

The NeoForge module targets **21.11.x**. Three changes from the 1.21.1 build:

- `@EventBusSubscriber` no longer has a `bus` attribute.
- `PacketDistributor.sendToServer` was removed; client-to-server sending moved to
  `ClientPacketDistributor`.
- Dependency ranges updated to `neoforge [21.11,)` and `minecraft [1.21.11,1.21.12)`.

NeoForge needs no refmap: it has run on official Mojang names since 1.20.2, so mixin selectors
resolve as written.

## Downloads are now labelled with the Minecraft version

Jars are named `dayz-inventory-<loader>-<minecraft>-<version>.jar`, e.g.
`dayz-inventory-fabric-1.21.11-1.4.0.jar`. With the mod shipping for three Minecraft versions, the
old name was genuinely ambiguous.

## Still on an older version?

Nothing changes for you. 1.20.1 (Fabric and Forge) and 1.21.1 (Fabric and NeoForge) keep being built
and will keep receiving fixes — pick the download matching your Minecraft version.

---

# DayZ Inventory 1.4.0 — now on Minecraft 1.21.1

**DayZ Inventory is now available for Minecraft 1.21.1 on Fabric and NeoForge.**

The DayZ UI is unchanged — the Vicinity grid, Proximity Scanner, 2x2 crafting, the 2.0x Hands slot
and drag-to-equip all behave exactly as they do on 1.20.1. This release is about bringing the mod
to the current Minecraft version, and it took real work to get there: 1.21 was one of the largest
API breaks in recent memory.

## NeoForge, not Forge

The 1.21.1 build targets **NeoForge**. Forge does not carry forward past 1.20.x — the ecosystem
moved to NeoForge — so this is a new implementation, not a port of the old Forge module. The 1.20.1
line still ships Forge as before, and both lines are maintained.

One nice consequence: NeoForge has used official Mojang names at runtime with no remapping since
1.20.2, so the refmap machinery that Forge 1.20.1 required is gone entirely.

## What had to change for 1.21

These are internal, but they explain the scale of the update:

- **Networking was replaced.** 1.20.5+ dropped per-channel receivers and buffer-based sending in
  favour of typed payloads. The transport was rewritten for both loaders, and the payload class is
  now shared between Fabric and NeoForge.
- **Item NBT became data components.** `ItemStack#getTag` no longer exists, which affected stack
  comparison when picking items up from the Vicinity grid.
- **`Block#use` was split into two methods** (`useItemOn` and `useWithoutItem`), which is what the
  chest and barrel hooks target.
- **The recipe API was reworked** around `RecipeHolder` and `CraftingInput`, affecting the 2x2
  crafting result.
- **Several rendering and input signatures changed** — screen scrolling, background rendering and
  the player-model render used by the Survivor panel.
- **The menu-opening contract changed**: Fabric now passes typed data where NeoForge still passes a
  buffer, so the screen handler supports both shapes.

## Also in this release

- **Requires Java 21** on 1.21.1 (Minecraft 1.20.5+ refuses to run on 17). The 1.20.1 build still
  targets Java 17.
- All optional integrations still work and remain optional: JEI / REI / EMI, Curios, and Trinkets
  on Fabric. The mod loads and runs fine with none of them installed.

## Still on 1.20.1?

Nothing changes for you. 1.20.1 continues to be built and released for both Fabric and Forge, and
will keep receiving fixes. Pick the download matching your Minecraft version.

---

# DayZ Inventory 1.4.0 (Minecraft 1.20.1)

This is a maintenance and stability release. There are no gameplay or UI changes — the DayZ
Vicinity grid, Proximity Scanner, 2x2 crafting grid, 2.0x Hands slot render and drag-to-equip panel
all behave exactly as before. What changed is the build, the licensing, and the foundation the mod
sits on.

**Available for Minecraft 1.20.1 on Fabric and Forge.**

## Relicensed to Apache 2.0

DayZ Inventory is now open source under the **Apache License 2.0**. The previous "All Rights
Reserved" terms have been removed everywhere — `LICENSE`, `README.md`, `gradle.properties`,
`build.gradle`, `fabric.mod.json` and `mods.toml`.

You are now free to use, modify, redistribute and ship this mod in modpacks without asking for
permission first.

## Fixed: Fabric would not load

This was the significant one. The shared mixin configuration declares a refmap named
`dayz-inventory.refmap.json`, but the Fabric build was actually producing `common-refmap.json`,
because the mixins live in the shared `common` module and Loom names refmaps after the project
directory.

The result was that Fabric shipped a refmap under a name nothing referenced, so every mixin
failed to remap at runtime. The mod's core behaviour — blocking vanilla auto-pickup, redirecting
chests and barrels into the DayZ container UI, and swapping the inventory screen — could not
apply.

The Fabric refmap is now generated under the declared name and verified to contain the correct
`named:intermediary` mappings.

Verified against a real Fabric 1.20.1 server: the mod loads, all four server mixins apply and the
server starts.

### Known limitation: Fabric development runs

`./gradlew :fabric:runClient` and `:fabric:runServer` start the game but do not apply mixins, so
the DayZ inventory screen is not redirected in a Fabric *development* environment. This is a
limitation of running Mixin on Fabric with Mojang official mappings, not a problem with the
released mod — the packaged Fabric jar is unaffected and was verified working.

If you are developing against the GUI, use `./gradlew :forge:runClient`, where mixins resolve
correctly. To test Fabric behaviour, drop the built jar into a real Fabric installation.

## Fixed: Forge crashed on startup

Forge was failing during Mixin application, before the game window or server console ever came up:

```
@Inject annotation on onPlayerTouch specifies a target class
'net/minecraft/class_1542', which is not supported
```

`class_1542` is the intermediary name for `ItemEntity`. Forge runs on SRG, not intermediary, so
Mixin was resolving the wrong refmap and could not apply a single mixin.

The cause was a duplicated mod classpath. The Forge project already compiled the shared `common`
sources directly into its own output, but the shared module was *also* being added as a separate
mod source and project dependency. That put a second copy of the mixin configs on the classpath
alongside `common`'s intermediary refmap, and Mixin picked that one up.

Forge no longer puts `common` on the mod classpath at all — it compiles and packages those sources
itself, and ships a single refmap containing correct `searge` mappings. Verified against a real
Forge 1.20.1 server: all four server mixins apply and the server starts.

## Fixed: Forge development runs

`./gradlew :forge:runClient` and `:forge:runServer` were failing for a second, related reason.
MixinGradle only injects the generated refmap into the packaged jar, never into the build output
that development runs load from, so those runs fell back to the wrong refmap. The correct refmap is
now copied into the Forge resources output as well.

## Compatibility: optional mods degrade gracefully

JEI, REI, EMI, Trinkets and Curios remain fully optional, and the code paths that probe for them
have been hardened so a missing optional dependency can never crash the game:

- Mod presence checks are now null-safe. If a probe runs before the loader has installed its
  platform helper, it reports "not loaded" instead of throwing.
- The chest and barrel mixins fall through to vanilla behaviour if the helper is not ready, rather
  than dereferencing it.
- The inventory redirect falls back to showing the vanilla inventory screen instead of crashing.

The recipe viewer button only appears when JEI, REI or EMI is actually present, and the
CURIOS / TRINKETS buttons only appear when those mods are present.

## Dependency metadata

- Fabric now declares `fabricloader >=0.15.0` instead of requiring a single pinned loader build,
  and lists JEI, REI, EMI, Trinkets and Curios as suggested rather than required.
- Forge metadata adds JEI as an optional dependency and corrects the Curios load ordering.

## Build and tooling

- **`gradlew` is now committed as executable.** It was previously stored non-executable, which
  broke `./gradlew` for anyone cloning the repository.
- **Removed the hardcoded Windows JDK path** from `gradle.properties`. It pointed at one
  contributor's machine and made CI and other developers' builds fail. Set `JAVA_HOME` instead.
- Pinned Fabric Loom to `1.6.12` rather than a moving `1.6-SNAPSHOT`.
- Increased the Gradle heap so the Forge toolchain stops running out of memory.

## GitHub Actions

The build workflow was rewritten. It previously uploaded `build/libs/`, which contains no mod
jars, and ran on JDK 25 against a Gradle version that does not support it.

It now runs on JDK 17, builds both loaders, uploads the Fabric and Forge jars as separate
artifacts, and fails loudly if either is missing. Pushing a `v*` tag additionally attaches both
jars to a GitHub Release.

## Issue tracking

Bug reports now go to this repository's own tracker:
<https://github.com/aacanadaa/DayZ-Inventory/issues>

The previous separate issue-tracker repository has been retired and all links in the README have
been updated.

## Repository housekeeping

- Removed a stray `err.log` and an unreferenced image that had been committed by accident.
- Rewrote `.gitignore` and `.gitattributes` so build output, run directories, logs and secrets
  stay out of the repository, and line endings are consistent across platforms.
- Added a `CLAUDE.md` documenting the multi-loader architecture and the build traps in this
  project.

## Publishing

Modrinth and CurseForge publish tasks now derive their display names from the project version
instead of hardcoding "1.3.0", so they can no longer go stale. Tokens continue to be read from
the `MODRINTH_TOKEN` and `CURSEFORGE_TOKEN` environment variables — nothing is hardcoded.

---

# DayZ Inventory 1.3.0

- Forge support restored, with Forge builds working natively (no Sinytra Connector required).
- Dependency metadata updated: Curios and Trinkets declared as optional.
- Issue tracking moved to a separate public tracker repository (since retired).

# DayZ Inventory 1.2.0

- Trinkets compatibility, with a TRINKETS button in the Survivor column header that temporarily
  opens the vanilla inventory screen so Trinkets can initialise and render its slots.
- Curios and Trinkets buttons sit side-by-side when both are installed, and align to the right
  when only one is present.
- Simplified the recipe viewer toggle to simulate an `O` keypress (GLFW 79), the standard shortcut
  for toggling the JEI / REI / EMI overlay.
- Compatibility confirmed for JEI, REI, EMI, Curios and Trinkets on Minecraft 1.20.1 (Fabric and
  Forge), Java 17+.
