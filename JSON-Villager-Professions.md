<html>
<body>
<!--StartFragment--><html><head></head><body><h1>JSON Villager Professions — Wiki</h1>
<p>Generate trade blocks quickly with the visual tool instead of writing them by hand: https://villager-json-generator.vercel.app/</p>
<p><code>JsonVillagerLoader</code> lets you define custom villager professions and their trades entirely in JSON, instead of writing Java code with <code>VillagerProfessionBuilder</code> / <code>SimpleTrade</code> by hand. Drop a JSON file in your mod's resources, point the loader at it, and it registers the profession for you.</p>
<blockquote>
<p>🔧 <strong>Want to build the JSON by hand-clicking instead of typing it?</strong>
Use the community trade generator: <strong>https://villager-json-generator.vercel.app/</strong>
It lets you pick items, costs, results, and trade levels visually and spits out JSON in the exact format this loader expects — paste the output straight into a <code>.json</code> file under your mod's resources.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#quick-start">Quick Start</a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#json-format-reference">JSON Format Reference</a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loading-methods">Loading Methods</a>
<ul>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loadresourcelib-modclass-resourcepath"><code>loadResource</code></a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loadalllib-modclass-folderpath"><code>loadAll</code></a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loadlib-json"><code>load</code></a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#field-reference">Field Reference</a>
<ul>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#top-level-fields">Top-level fields</a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#trade-object-fields">Trade object fields</a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#cost--result-object-fields">Cost / Result object fields</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#registry-id-resolution">Registry ID Resolution</a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#error-handling">Error Handling</a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#notes--gotchas">Notes &amp; Gotchas</a></li>
<li><a href="https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#full-example">Full Example</a></li>
</ul>
<hr>
<h2>Quick Start</h2>
<ol>
<li>Create a folder for your profession JSON files, e.g. <code>src/main/resources/villagers/</code>.</li>
<li>Add a JSON file per profession (or generate one with the <a href="https://villager-json-generator.vercel.app/">trade generator</a>).</li>
<li>Load them all at once during mod setup:</li>
</ol>
<pre><code class="language-java">public class MyMod {
    public static final SimpleVillagerLib LIB = new SimpleVillagerLib("mymod");

    public static void init() {
        JsonVillagerLoader.loadAll(LIB, MyMod.class, "/villagers");
        // That's it — registration and flush are handled internally.
    }
}
</code></pre>
<p>No call to <code>LIB.register()</code> is needed — both <code>loadAll</code> and <code>loadResource</code> do that for you.</p>
<hr>
<h2>JSON Format Reference</h2>
<pre><code class="language-json">{
  "name": "andesite_worker",
  "workstation": "minecraft:smooth_stone",
  "max_villagers": 1,
  "search_range": 1,
  "work_sound": "minecraft:entity.villager.work_armorer",
  "enabled": true,
  "trades": {
    "1": [
      {
        "cost": { "item": "minecraft:emerald", "count": 9 },
        "cost2": { "item": "minecraft:cobblestone", "count": 6 },
        "result": { "item": "minecraft:iron_ingot", "count": 2 },
        "max_trades": 5,
        "xp": 3,
        "price_multiplier": 0.07
      }
    ],
    "2": [
      { "cost": { "item": "minecraft:emerald", "count": 5 }, "result": { "item": "minecraft:diamond" } }
    ]
  }
}
</code></pre>
<p><code>trades</code> is a map of <strong>villager level → array of trade objects</strong>. Levels are the usual 1–5 (Novice through Master), but the loader itself doesn't cap the number — it just needs to parse as an integer.</p>
<hr>
<h2>Loading Methods</h2>
<h3><code>loadResource(lib, modClass, resourcePath)</code></h3>
<p>Loads a <strong>single</strong> profession from one classpath resource file.</p>
<pre><code class="language-java">JsonVillagerLoader.loadResource(LIB, MyMod.class, "/villagers/andesite_worker.json");
</code></pre>
<ul>
<li><code>resourcePath</code> is resolved via <code>modClass.getResourceAsStream(...)</code>, so it's relative to your mod's resources root (leading <code>/</code> recommended).</li>
<li>Calls <code>lib.register()</code> internally — don't call it again yourself.</li>
<li>Throws <code>RuntimeException</code> if the file can't be read, or <code>IllegalArgumentException</code> if it exists but isn't valid.</li>
</ul>
<h3><code>loadAll(lib, modClass, folderPath)</code></h3>
<p>Auto-discovers and loads <strong>every</strong> <code>*.json</code> file directly inside a classpath folder (non-recursive — subfolders are ignored).</p>
<pre><code class="language-java">JsonVillagerLoader.loadAll(LIB, MyMod.class, "/villagers");
</code></pre>
<ul>
<li>Works both in a dev environment (folder on disk) and inside a built jar (uses <code>FileSystems.newFileSystem</code> to browse jar contents when needed).</li>
<li>Throws <code>IllegalArgumentException</code> if the folder doesn't exist or contains no <code>.json</code> files.</li>
<li>Registers everything and flushes the lib — no manual <code>register()</code> call needed.</li>
<li>Just drop new JSON files in the folder; no file list or manifest to maintain.</li>
</ul>
<h3><code>load(lib, json)</code></h3>
<p>Lower-level entry point: parses and registers one profession from an <strong>already-parsed</strong> <code>JsonObject</code>, in case you're loading JSON from somewhere other than the classpath (network, config folder, generated at runtime, etc.).</p>
<pre><code class="language-java">JsonObject json = new Gson().fromJson(someReader, JsonObject.class);
JsonVillagerLoader.load(LIB, json);
LIB.register(); // you ARE responsible for calling this yourself with load()
</code></pre>
<p>⚠️ Unlike <code>loadResource</code> / <code>loadAll</code>, <code>load(...)</code> does <strong>not</strong> call <code>lib.register()</code> for you — you must flush the lib yourself once you're done loading.</p>
<hr>
<h2>Field Reference</h2>
<h3>Top-level fields</h3>

Field | Type | Required | Default | Notes
-- | -- | -- | -- | --
name | string | ✅ | — | Profession id/name. Used in all error messages.
workstation | string (registry id) | ✅ | — | Block id, e.g. minecraft:smooth_stone. Resolved lazily via a Supplier, so it's safe even if this block is registered after the JSON loads.
max_villagers | int | ❌ | builder default | Max villagers that can hold this profession.
search_range | int | ❌ | builder default | Workstation search radius.
work_sound | string (registry id) | ❌ | builder default | Sound event id, e.g. minecraft:entity.villager.work_armorer.
enabled | boolean | ❌ | builder default | Wrapped as () -> enabled — a static toggle, not dynamic per-tick logic.
trades | object | ❌ | none | Map of level (string key, parsed as int) → array of trade objects.


<p>Every thrown message includes the profession <code>name</code>, so multi-profession folders are easy to debug.</p>
<hr>
<h2>Notes &amp; Gotchas</h2>
<ul>
<li><strong>You never call <code>lib.register()</code> yourself</strong> when using <code>loadResource</code> or <code>loadAll</code> — it's handled internally, and the underlying flush only registers each mod id once, so it's safe to also register code-defined professions on the same <code>lib</code> elsewhere.</li>
<li><code>load(lib, json)</code> is the one exception — it does <strong>not</strong> auto-register, since it's meant to be composable with your own loading pipeline.</li>
<li><code>loadAll</code> is <strong>non-recursive</strong> — nested subfolders are ignored. Keep all profession files flat in one folder, or call <code>loadAll</code> once per subfolder.</li>
<li>Both dev-environment (loose files) and packaged-jar (zipped resources) classpaths are supported for <code>loadAll</code>, using <code>FileSystems.newFileSystem</code> when the resource isn't a plain file-system path.</li>
<li>Trade level keys are JSON object keys (strings), but must parse as integers (<code>"1"</code>, <code>"2"</code>, etc.) — matching the profession level system (1 = Novice … 5 = Master).</li>
</ul>
<hr>
<h2>Full Example</h2>
<pre><code class="language-json">{
  "name": "andesite_worker",
  "workstation": "minecraft:smooth_stone",
  "max_villagers": 1,
  "search_range": 1,
  "work_sound": "minecraft:entity.villager.work_armorer",
  "enabled": true,
  "trades": {
    "1": [
      {
        "cost": { "item": "minecraft:emerald", "count": 9 },
        "cost2": { "item": "minecraft:cobblestone", "count": 6 },
        "result": { "item": "minecraft:iron_ingot", "count": 2 },
        "max_trades": 5,
        "xp": 3,
        "price_multiplier": 0.07
      }
    ],
    "2": [
      {
        "cost": { "item": "minecraft:emerald", "count": 5 },
        "result": { "item": "minecraft:diamond" }
      }
    ],
    "3": [
      {
        "cost": { "item": "minecraft:emerald", "count": 12 },
        "result": { "item": "minecraft:netherite_scrap" },
        "max_trades": 2,
        "xp": 10,
        "price_multiplier": 0.2
      }
    ]
  }
}
</code></pre>
<pre><code class="language-java">public class MyMod {
    public static final SimpleVillagerLib LIB = new SimpleVillagerLib("mymod");

    public static void init() {
        // Loads every JSON file in resources/villagers/
        JsonVillagerLoader.loadAll(LIB, MyMod.class, "/villagers");
    }
}
</code></pre>
<p>Generate trade blocks quickly with the visual tool instead of writing them by hand: <strong>https://villager-json-generator.vercel.app/</strong></p></body></html><!--EndFragment-->
</body>
</html># JSON Villager Professions — Wiki

Generate trade blocks quickly with the visual tool instead of writing them by hand: https://villager-json-generator.vercel.app/

`JsonVillagerLoader` lets you define custom villager professions and their trades entirely in JSON, instead of writing Java code with `VillagerProfessionBuilder` / `SimpleTrade` by hand. Drop a JSON file in your mod's resources, point the loader at it, and it registers the profession for you.

> 🔧 **Want to build the JSON by hand-clicking instead of typing it?**
> Use the community trade generator: **https://villager-json-generator.vercel.app/**
> It lets you pick items, costs, results, and trade levels visually and spits out JSON in the exact format this loader expects — paste the output straight into a `.json` file under your mod's resources.

---

## Table of Contents

- [[Quick Start](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#quick-start)](#quick-start)
- [[JSON Format Reference](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#json-format-reference)](#json-format-reference)
- [[Loading Methods](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loading-methods)](#loading-methods)
  - [`[loadResource](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loadresourcelib-modclass-resourcepath)`](#loadresourcelib-modclass-resourcepath)
  - [`[loadAll](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loadalllib-modclass-folderpath)`](#[load](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#loadlib-json)alllib-modclass-folderpath)
  - [`load`](#loadlib-json)
- [[Field Reference](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#field-reference)](#field-reference)
  - [[Top-level fields](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#top-level-fields)](#top-level-fields)
  - [[Trade object fields](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#trade-object-fields)](#trade-object-fields)
  - [[Cost / Result object fields](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#cost--result-object-fields)](#cost--result-object-fields)
- [[Registry ID Resolution](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#registry-id-resolution)](#registry-id-resolution)
- [[Error Handling](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#error-handling)](#error-handling)
- [[Notes & Gotchas](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#notes--gotchas)](#notes--gotchas)
- [[Full Example](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#full-example)](#full-example)

---

## Quick Start

1. Create a folder for your profession JSON files, e.g. `src/main/resources/villagers/`.
2. Add a JSON file per profession (or generate one with the [[trade generator](https://villager-json-generator.vercel.app/)](https://villager-json-generator.vercel.app/)).
3. Load them all at once during mod setup:

```java
public class MyMod {
    public static final SimpleVillagerLib LIB = new SimpleVillagerLib("mymod");

    public static void init() {
        JsonVillagerLoader.loadAll(LIB, MyMod.class, "/villagers");
        // That's it — registration and flush are handled internally.
    }
}
```

No call to `LIB.register()` is needed — both `loadAll` and `loadResource` do that for you.

---

## JSON Format Reference

```json
{
  "name": "andesite_worker",
  "workstation": "minecraft:smooth_stone",
  "max_villagers": 1,
  "search_range": 1,
  "work_sound": "minecraft:entity.villager.work_armorer",
  "enabled": true,
  "trades": {
    "1": [
      {
        "cost": { "item": "minecraft:emerald", "count": 9 },
        "cost2": { "item": "minecraft:cobblestone", "count": 6 },
        "result": { "item": "minecraft:iron_ingot", "count": 2 },
        "max_trades": 5,
        "xp": 3,
        "price_multiplier": 0.07
      }
    ],
    "2": [
      { "cost": { "item": "minecraft:emerald", "count": 5 }, "result": { "item": "minecraft:diamond" } }
    ]
  }
}
```

`trades` is a map of **villager level → array of trade objects**. Levels are the usual 1–5 (Novice through Master), but the loader itself doesn't cap the number — it just needs to parse as an integer.

---

## Loading Methods

### `loadResource(lib, modClass, resourcePath)`

Loads a **single** profession from one classpath resource file.

```java
JsonVillagerLoader.loadResource(LIB, MyMod.class, "/villagers/andesite_worker.json");
```

- `resourcePath` is resolved via `modClass.getResourceAsStream(...)`, so it's relative to your mod's resources root (leading `/` recommended).
- Calls `lib.register()` internally — don't call it again yourself.
- Throws `RuntimeException` if the file can't be read, or `IllegalArgumentException` if it exists but isn't valid.

### `loadAll(lib, modClass, folderPath)`

Auto-discovers and loads **every** `*.json` file directly inside a classpath folder (non-recursive — subfolders are ignored).

```java
JsonVillagerLoader.loadAll(LIB, MyMod.class, "/villagers");
```

- Works both in a dev environment (folder on disk) and inside a built jar (uses `FileSystems.newFileSystem` to browse jar contents when needed).
- Throws `IllegalArgumentException` if the folder doesn't exist or contains no `.json` files.
- Registers everything and flushes the lib — no manual `register()` call needed.
- Just drop new JSON files in the folder; no file list or manifest to maintain.

### `load(lib, json)`

Lower-level entry point: parses and registers one profession from an **already-parsed** `JsonObject`, in case you're loading JSON from somewhere other than the classpath (network, config folder, generated at runtime, etc.).

```java
JsonObject json = new Gson().fromJson(someReader, JsonObject.class);
JsonVillagerLoader.load(LIB, json);
LIB.register(); // you ARE responsible for calling this yourself with load()
```

⚠️ Unlike `loadResource` / `loadAll`, `load(...)` does **not** call `lib.register()` for you — you must flush the lib yourself once you're done loading.

---

## Field Reference

### Top-level fields

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `name` | string | ✅ | — | Profession id/name. Used in all error messages. |
| `workstation` | string (registry id) | ✅ | — | Block id, e.g. `minecraft:smooth_stone`. Resolved **lazily** via a `Supplier`, so it's safe even if this block is registered after the JSON loads. |
| `max_villagers` | int | ❌ | builder default | Max villagers that can hold this profession. |
| `search_range` | int | ❌ | builder default | Workstation search radius. |
| `work_sound` | string (registry id) | ❌ | builder default | Sound event id, e.g. `minecraft:entity.villager.work_armorer`. |
| `enabled` | boolean | ❌ | builder default | Wrapped as `() -> enabled` — a static toggle, not dynamic per-tick logic. |
| `trades` | object | ❌ | none | Map of level (string key, parsed as int) → array of trade objects. |

### Trade object fields

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `cost` | object | ✅ | — | Primary cost. See [[Cost / Result fields](https://claude.ai/chat/29e4f94e-b652-46da-b7bd-843a9316d84c#cost--result-object-fields)](#cost--result-object-fields). |
| `cost2` | object | ❌ | none | Secondary cost item. |
| `result` | object | ✅ | — | What the villager gives in return. |
| `max_trades` | int | ❌ | `SimpleTrade` default | Uses count before restock. |
| `xp` | int | ❌ | `SimpleTrade` default | XP given to the villager. |
| `price_multiplier` | float | ❌ | `SimpleTrade` default | Standard MC price-multiplier mechanic. |

### Cost / Result object fields

| Field | Type | Required | Default |
|---|---|---|---|
| `item` | string (registry id) | ✅ | — |
| `count` | int | ❌ | `1` |

---

## Registry ID Resolution

- **Workstation** (`workstation`) is resolved **lazily**, via a `Supplier<Block>` — equivalent to calling `.workstation(...)` with a supplier in the fluent builder API. Safe to reference blocks registered after this JSON is processed.
- **Items** (`cost`, `cost2`, `result`) and the **work sound** are resolved **eagerly**, at JSON-parse time. This mirrors `SimpleTrade`'s existing eager item lookup.

> **Important ordering rule:** because items/sounds resolve immediately, load your JSON professions **after** your own custom items and sounds have been registered. If a referenced id isn't in the registry yet, loading fails immediately with an `IllegalArgumentException`.

All ids are parsed with `ResourceLocation.parse(...)` and checked against the relevant `BuiltInRegistries` (`BLOCK`, `ITEM`, `SOUND_EVENT`).

---

## Error Handling

The loader is intentionally strict — **bad JSON fails loudly at startup** rather than silently no-opping:

| Failure | Exception |
|---|---|
| Resource/folder not found on classpath | `IllegalArgumentException` |
| I/O error while reading a file | `RuntimeException` (wraps the `IOException`) |
| Folder scan fails (bad URI, jar FS error, etc.) | `RuntimeException` |
| Folder exists but has no `.json` files | `IllegalArgumentException` |
| Missing required field (`name`, `workstation`, `cost`, `result`, `item`) | `IllegalArgumentException`, names the profession |
| Non-integer trade level key (e.g. `"a"` instead of `"1"`) | `IllegalArgumentException` |
| Invalid or unresolvable registry id (block/item/sound) | `IllegalArgumentException`, names the profession, the id, and the kind |

Every thrown message includes the profession `name`, so multi-profession folders are easy to debug.

---

## Notes & Gotchas

- **You never call `lib.register()` yourself** when using `loadResource` or `loadAll` — it's handled internally, and the underlying flush only registers each mod id once, so it's safe to also register code-defined professions on the same `lib` elsewhere.
- `load(lib, json)` is the one exception — it does **not** auto-register, since it's meant to be composable with your own loading pipeline.
- `loadAll` is **non-recursive** — nested subfolders are ignored. Keep all profession files flat in one folder, or call `loadAll` once per subfolder.
- Both dev-environment (loose files) and packaged-jar (zipped resources) classpaths are supported for `loadAll`, using `FileSystems.newFileSystem` when the resource isn't a plain file-system path.
- Trade level keys are JSON object keys (strings), but must parse as integers (`"1"`, `"2"`, etc.) — matching the profession level system (1 = Novice … 5 = Master).

---

## Full Example

```json
{
  "name": "andesite_worker",
  "workstation": "minecraft:smooth_stone",
  "max_villagers": 1,
  "search_range": 1,
  "work_sound": "minecraft:entity.villager.work_armorer",
  "enabled": true,
  "trades": {
    "1": [
      {
        "cost": { "item": "minecraft:emerald", "count": 9 },
        "cost2": { "item": "minecraft:cobblestone", "count": 6 },
        "result": { "item": "minecraft:iron_ingot", "count": 2 },
        "max_trades": 5,
        "xp": 3,
        "price_multiplier": 0.07
      }
    ],
    "2": [
      {
        "cost": { "item": "minecraft:emerald", "count": 5 },
        "result": { "item": "minecraft:diamond" }
      }
    ],
    "3": [
      {
        "cost": { "item": "minecraft:emerald", "count": 12 },
        "result": { "item": "minecraft:netherite_scrap" },
        "max_trades": 2,
        "xp": 10,
        "price_multiplier": 0.2
      }
    ]
  }
}
```

```java
public class MyMod {
    public static final SimpleVillagerLib LIB = new SimpleVillagerLib("mymod");

    public static void init() {
        // Loads every JSON file in resources/villagers/
        JsonVillagerLoader.loadAll(LIB, MyMod.class, "/villagers");
    }
}
```

Generate trade blocks quickly with the visual tool instead of writing them by hand: **https://villager-json-generator.vercel.app/**