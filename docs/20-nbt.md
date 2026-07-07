# NBT

**NBT** (Named Binary Tag) is the tree-structured, self-describing binary format Minecraft uses for almost all persistent and networked data: item stacks, entities, block entities, `level.dat`, chunk sub-storage, structures, recipes, and many packet payloads. PowerNukkitX has two layers:

1. **`cn.nukkit.nbt.tag.*`** — the in-memory tag classes (`CompoundTag`, `ListTag`, `IntTag`, …). This is the everyday API almost all server and plugin code touches. Tags are mutable Java objects with a fluent `putX`/`getX` interface.
2. **`org.cloudburstmc.nbt`** (the CloudburstMC NBT library, `NbtUtils` / `NbtMap`) — the actual byte-level reader/writer. PowerNukkitX does **not** ship its own `NBTIO`; it delegates serialization to CloudburstMC and bridges between the two representations with `CompoundTag.toNetwork()` / `CompoundTag.fromNetwork(NbtMap)`.

All tag classes live in `src/main/java/cn/nukkit/nbt/tag/`. The tag-id constants and factory are in `Tag.java`.

## Tag types

Every tag extends the abstract `Tag` (`Tag.java:5`) and carries a one-byte type id (`Tag.java:6-18`). `Tag.newTag(byte)` (`Tag.java:50`) constructs an empty tag from an id; `Tag.getTagType(Class)` (`Tag.java:88`) does the reverse.

| Tag class | Tag id | Constant | Java payload |
|-----------|:------:|----------|--------------|
| `EndTag` | 0 | `TAG_End` | *(none — list/compound terminator)* |
| `ByteTag` | 1 | `TAG_Byte` | `byte` |
| `ShortTag` | 2 | `TAG_Short` | `short` |
| `IntTag` | 3 | `TAG_Int` | `int` |
| `LongTag` | 4 | `TAG_Long` | `long` |
| `FloatTag` | 5 | `TAG_Float` | `float` |
| `DoubleTag` | 6 | `TAG_Double` | `double` |
| `ByteArrayTag` | 7 | `TAG_Byte_Array` | `byte[]` |
| `StringTag` | 8 | `TAG_String` | `String` (UTF-8) |
| `ListTag<T>` | 9 | `TAG_List` | ordered list of same-typed tags |
| `CompoundTag` | 10 | `TAG_Compound` | `Map<String, Tag>` |
| `IntArrayTag` | 11 | `TAG_Int_Array` | `int[]` |
| `LongArrayTag` | 12 | `TAG_Long_Array` | `long[]` |

`ByteTag`, `ShortTag`, `IntTag`, `LongTag`, `FloatTag`, and `DoubleTag` all extend `NumberTag<T extends Number>` (`NumberTag.java:8`), which exposes `getData()` returning a boxed `Number`. This is why `CompoundTag.getInt` can read any numeric tag and coerce it via `Number.intValue()` (`CompoundTag.java:243`) — numeric getters are lenient about the stored subtype. There is no dedicated boolean tag: `putBoolean`/`getBoolean` store a `ByteTag` of `0`/`1` (`CompoundTag.java:99`, `CompoundTag.java:320`).

## CompoundTag — the everyday API

`CompoundTag` (`CompoundTag.java:14`) is a string-keyed map of tags, backed by a `LinkedHashMap` so insertion order is preserved. It is what you get from `item.getNamedTag()`, `blockEntity.namedTag`, player data, and so on.

**Writing.** Every `putX` wraps a primitive in the matching tag and returns `this`, so calls chain:

```java
CompoundTag tag = new CompoundTag()
    .putString("id", "minecraft:diamond_sword")
    .putByte("Count", 1)
    .putShort("Damage", 0)
    .putBoolean("Unbreakable", true)
    .putCompound("display", new CompoundTag()
        .putString("Name", "§bExcalibur"));
```

`putX` methods: `putByte`, `putShort`, `putInt`, `putLong`, `putFloat`, `putDouble`, `putString`, `putBoolean`, `putByteArray`, `putIntArray`, `putList`, `putCompound`, plus raw `put(name, Tag)` and bulk `putAll(CompoundTag)` (`CompoundTag.java:39-109`).

**Reading.** Each `getX` has a no-default form (returning a type-appropriate zero/empty — `0`, `""`, empty array, empty compound/list) and a `getX(name, default)` overload (`CompoundTag.java:184-298`). Reading a missing key never throws; it returns the default.

```java
int count      = tag.getByte("Count");            // 0 if absent
String id      = tag.getString("id");             // "" if absent
CompoundTag dp = tag.getCompound("display");      // empty CompoundTag if absent
```

**Presence & typed checks.** `contains(name)` / `exist(name)` test key presence; the typed `containsX` variants also assert the stored tag type — `containsCompound`, `containsString`, `containsList`, `containsList(name, type)`, `containsNumber`, `containsByte`, `containsInt`, etc. (`CompoundTag.java:115-171`).

**Removal.** `remove(String...)` deletes one or more keys and returns `this` (`CompoundTag.java:173`); `removeAndGet(name)` deletes and returns the tag (`CompoundTag.java:180`).

**Other utilities.** `getTags()` returns a copy of the backing map, `getEntrySet()` an unmodifiable view, `isEmpty()`, and `copy()` for a deep clone (`CompoundTag.java:300-359`). Equality and `hashCode` are content-based (`CompoundTag.java:361`).

> Related classes: `CompoundTagView` (read-only view), `LinkedCompoundTag` / `TreeMapCompoundTag` (alternate map backings passed to the `CompoundTag(Map)` constructor) exist in the same package for special cases.

## ListTag

`ListTag<T extends Tag>` (`ListTag.java:14`) is a homogeneous, ordered list — every element must share the element type id stored in the public `type` field. `add(T)` sets `type` from the added tag and appends (`ListTag.java:74`); building a list therefore requires no explicit type declaration:

```java
ListTag<CompoundTag> ench = new ListTag<>();
ench.add(new CompoundTag().putShort("id", 16).putShort("lvl", 3));
ench.add(new CompoundTag().putShort("id", 17).putShort("lvl", 2));
tag.putList("ench", ench);
```

Access with `get(int)`, `getAll()` (a copy), `size()`, `setAll(List)`, `remove(...)`, `addAll(...)` (`ListTag.java:109-135`). To pull a typed list out of a compound, use the class-parameterized getter which infers `T`:

```java
ListTag<CompoundTag> items = tag.getList("Items", CompoundTag.class);   // CompoundTag.java:229
```

An empty list has `type == 0` (`TAG_End`) until the first element is added; `containsList(name, type)` treats an empty list as matching any requested type (`CompoundTag.java:143`).

## Serialization: NBTIO via CloudburstMC

There is no `cn.nukkit.nbt.NBTIO`. Reading/writing raw NBT bytes goes through `org.cloudburstmc.nbt.NbtUtils`, which returns `NBTInputStream` / `NBTOutputStream` wrappers. Because CloudburstMC operates on its own `NbtMap`, PowerNukkitX converts across the boundary:

- **Write:** `nbtOutputStream.writeTag(myCompoundTag.toNetwork())` — `CompoundTag.toNetwork()` (`CompoundTag.java:386`) recursively builds an `NbtMap`. `ListTag.toNetwork()` builds an `NbtList`, inferring the `NbtType` from the runtime class of the first converted element to avoid id-mapping mismatches (`ListTag.java:163`).
- **Read:** `CompoundTag.fromNetwork((NbtMap) nbtInputStream.readTag())` (`CompoundTag.java:394`) walks the `NbtMap` back into `CompoundTag`/`ListTag`/primitive tags via `fromNetworkValue` (`CompoundTag.java:402`).

### Byte order and format variants

The variant of `NbtUtils` you pick determines endianness and integer encoding. This is the single most important thing to get right — a Bedrock world is little-endian, but Java-heritage resources are big-endian.

| Factory | Byte order | Ints | Compression | Used for |
|---------|-----------|------|-------------|----------|
| `createReader` / `createWriter` | **big-endian** | fixed | none | Java-style / internal gamedata blobs |
| `createReaderLE` / `createWriterLE` | **little-endian** | fixed | none | Bedrock disk: `level.dat`, LevelDB chunk data, item tags, structures |
| `createNetworkReader` / `createNetworkWriter` | little-endian | **varint** | none | Bedrock network packets |
| `createGZIPReader` / `createGZIPWriter` | big-endian | fixed | GZIP | compressed resource/data files, offline player data |

Concrete groundings:

- **Item tags** are written little-endian: `Item.writeCompoundTag` uses `createWriterLE` (`Item.java:1308`); `Item.parseCompoundTag` tries `createReaderLE` first, then falls back to big-endian `createReader` for legacy data (`Item.java:1288`).
- **`level.dat`** is little-endian with a magic-number header: `LevelDBProvider.writeLevelDat` writes the magic bytes then `createWriterLE(...).writeTag(...)` (`LevelDBProvider.java:151`).
- **LevelDB chunks / sub-chunk palettes** use little-endian on disk: `Palette` (`Palette.java:113`, `Palette.java:213`), `LevelDBChunkSerializer` (`LevelDBChunkSerializer.java:350`), `LevelDBStorage` (`LevelDBStorage.java:92`).
- **Network sub-chunk / cache payloads** use `createNetworkWriter` (varint) — `LevelDBProvider.java:358`.
- **Offline player data** is GZIP big-endian: read with `createGZIPReader` (`Server.java:1996`), written with `createGZIPWriter` (`Server.java:2111`).
- **Bundled gamedata** (block-state palette, biomes, entities, structures, creative items) is loaded at registry init via `createGZIPReader` / `createReaderLE` — see `BlockStateRegistry.java:31`, `BiomeRegistry.java:74`, `EntityRegistry.java:576`, `CreativeItemRegistry.java:112`.

## SNBT (string form)

Every tag implements `toSNBT()` and `toSNBT(int space)` (`Tag.java:23`) producing Mojang's stringified-NBT text: compounds as `{"key":value,...}` (`CompoundTag.java:334`), lists as `[a,b,c]` (`ListTag.java:51`), and typed suffixes/prefixes on scalars and arrays — `12b` for a byte (`ByteTag.java:43`), `[B;1b,2b]` for a byte array (`ByteArrayTag.java:31`). The `space` overload pretty-prints with indentation. `toString()` is separate and produces a verbose human-readable dump, not SNBT.

SNBT here is **output only** — there is no SNBT parser in this package. To build tags programmatically use the `CompoundTag`/`ListTag` API; to read binary NBT use `NbtUtils` + `fromNetwork`.

## Where NBT is used

| Subsystem | Carrier | Notes |
|-----------|---------|-------|
| Items | `Item` custom name/lore/enchants | stored as raw bytes, exposed via `getNamedTag()`; see [Items](05-items.md) |
| Block entities | `BlockEntity.namedTag` (`CompoundTag`) | loaded/saved per tile; see [Block Entities](08-block-entities.md) |
| Entities | entity save/load compounds | position, attributes, custom data; see [Entities](06-entities.md) |
| Levels | `level.dat`, chunk & palette storage | little-endian LevelDB; see [Levels & Worlds](07-levels-and-worlds.md) |
| Network | packet fields (block states, item extra-data, structures) | little-endian + varint; see [Network & Protocol](09-network-and-protocol.md) |
| Registries | bundled gamedata blobs under `resources/gamedata/` & `mappings/` | GZIP/LE at init; see [Registries](03-registries.md) |
| Player data | offline `CompoundTag` in `playerDataDB` | GZIP big-endian |

## Example: build, serialize, read back

```java
import cn.nukkit.nbt.tag.CompoundTag;
import cn.nukkit.nbt.tag.ListTag;
import org.cloudburstmc.nbt.NbtMap;
import org.cloudburstmc.nbt.NbtUtils;
import org.cloudburstmc.nbt.NBTInputStream;
import org.cloudburstmc.nbt.NBTOutputStream;
import java.io.*;

// 1. Build a tag tree with the everyday API
CompoundTag tag = new CompoundTag()
    .putString("id", "minecraft:chest")
    .putInt("x", 10).putInt("y", 64).putInt("z", -3)
    .putList("Items", new ListTag<CompoundTag>()
        .add(new CompoundTag().putByte("Slot", 0).putString("id", "minecraft:apple").putByte("Count", 5)));

// 2. Serialize to bytes (Bedrock disk format = little-endian)
byte[] bytes;
try (ByteArrayOutputStream bos = new ByteArrayOutputStream();
     NBTOutputStream out = NbtUtils.createWriterLE(bos)) {
    out.writeTag(tag.toNetwork());          // CompoundTag -> NbtMap -> bytes
    bytes = bos.toByteArray();
}

// 3. Read it back
CompoundTag restored;
try (ByteArrayInputStream bis = new ByteArrayInputStream(bytes);
     NBTInputStream in = NbtUtils.createReaderLE(bis)) {
    restored = CompoundTag.fromNetwork((NbtMap) in.readTag());
}

assert restored.getString("id").equals("minecraft:chest");
assert restored.getList("Items", CompoundTag.class).get(0).getByte("Count") == 5;
```

For a network payload swap `createWriterLE`/`createReaderLE` for `createNetworkWriter`/`createNetworkReader`; for a compressed file use `createGZIPWriter`/`createGZIPReader`. The `toNetwork()` / `fromNetwork()` bridge is identical in every case.

## Related

- [Items](05-items.md) — `getNamedTag()`, item extra-data, and how item NBT round-trips to bytes.
- [Block Entities](08-block-entities.md) — `namedTag` load/save for chests, signs, furnaces.
- [Entities](06-entities.md) — entity save/load compounds.
- [Levels & Worlds](07-levels-and-worlds.md) — `level.dat`, LevelDB chunk and palette serialization.
- [Network & Protocol](09-network-and-protocol.md) — varint network NBT in packets.
- [Registries](03-registries.md) — bundled gamedata blobs loaded at init.
- [Utilities & Internals](21-utilities-and-internals.md) — `Binary` and other low-level helpers used by tag serialization.
