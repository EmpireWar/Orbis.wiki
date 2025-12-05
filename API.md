# API

For plugin developers integrating with Orbis.

## Dependency

Replace `PLATFORM` with `paper`, `fabric`, `neoforge`, or `sponge`. For the common API, use `common` without `-api` prefix. Replace `VERSION` accordingly, with the same version as the latest release (e.g. `1.0.0`).

Gradle Kotlin DSL:
```kts
repositories {
    maven("https://repo.empirewar.org/releases")
}

dependencies {
    compileOnly("org.empirewar.orbis:PLATFORM-api:VERSION")
}
```

### 🌐 Accessing the RegionisedWorld
```java
RegionisedWorld worldSet = OrbisAPI.get().getRegionisedWorld(Key.key("minecraft", "overworld"));
```

### 🏳️ Registering Custom Flags
You can define and register your own region flags. **Registering a flag requires a [Codec](https://github.com/Mojang/DataFixerUpper) from Mojang DFU for serialisation!**

> [!IMPORTANT]
> You must register custom flags prior to Orbis' being fully enabled (i.e. before `onEnable()` on Bukkit platforms).
> The flags registry will be frozen once Orbis' has loaded, and you will not be able to add new flags.

Here’s how Orbis registers its default flags and how you can register your own:

```java
// Register your flag (in plugin init)
RegistryRegionFlag<Boolean> CAN_FLY = RegistryRegionFlag.<Boolean>builder()
    .key(Key.key("myplugin", "can_fly"))
    .codec(Codec.BOOL) // Mojang DFU Codec
    .defaultValue(() -> false)
    .description("Whether players can fly in this region")
    .build();
OrbisRegistries.FLAGS.register(CAN_FLY.key(), CAN_FLY);

// Usage in a region:
region.addFlag(CAN_FLY);
region.setFlag(CAN_FLY, true); // Allow flying in this region
```

To query a flag on a region:
```java
Optional<Boolean> canFly = region.query(RegionQuery.Flag.<Boolean>builder()
    .flag(CAN_FLY)
    .build())
    .result();
```

---

### 🔍 Queries
You can perform advanced queries on regions and worlds. Here are real examples:

**Query all regions at a position:**
```java
Set<Region> regions = worldSet.query(RegionQuery.Position.builder()
    .position(new Vector3d(-580, 81, -26))
    .build())
    .result();
```

**Chained query: check if a flag is allowed at a position:**
```java
boolean canBreak = worldSet.query(RegionQuery.Position.builder()
        .position(-580, 81, -26))
    .query(RegionQuery.Flag.builder(DefaultFlags.CAN_BREAK))
    .result()
    .orElse(true);
```

**Priority and parent region queries:**
```java
Region region = new Region("test", new CuboidArea());
GlobalRegion parent = new GlobalRegion("parent");
parent.addFlag(DefaultFlags.CAN_BREAK);
parent.setFlag(DefaultFlags.CAN_BREAK, false);
region.addParent(parent);

Optional<Boolean> canBreak = region.query(RegionQuery.Flag.builder(DefaultFlags.CAN_BREAK)).result();
// canBreak will be false due to parent
```

**Complex world query with priorities:**
```java
// If multiple regions overlap, highest priority wins
final boolean canBreak = worldSet.query(RegionQuery.Position.builder()
        .position(new Vector3d(4, 4, 4))
        .build())
    .query(RegionQuery.Flag.<Boolean>builder()
        .flag(DefaultFlags.CAN_BREAK)
        .build())
    .result()
    .orElse(true);
```

### Other Examples
You may be able to find other examples in the [tests](https://github.com/EmpireWar/Orbis/tree/main/common/src/test/java/org/empirewar/orbis).

## 🎉 Events
Orbis fires events for every platform:
- **RegionEnterEvent**
- **RegionLeaveEvent**

Listen to these to react to players entering or leaving regions!

## 📖 Javadocs
Full documentation is available at:
[Orbis Javadocs](https://repo.empirewar.org/javadoc/snapshots/org/empirewar/orbis/common/latest)