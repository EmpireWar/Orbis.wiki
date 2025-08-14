# API

For plugin developers integrating with Orbis.

## Dependency

Replace `PLATFORM` with `paper`, `fabric`, `neoforge`, or `sponge`. Replace `VERSION` accordingly, with the same version as the latest release (e.g. `1.0.0`).

Gradle Kotlin DSL:
```kts
repositories {
    maven("https://repo.empirewar.org/releases")
}

dependencies {
    compileOnly("org.empirewar.orbis:PLATFORM-api:VERSION")
}
```

## Getting the API instance
```java
OrbisAPI api = OrbisAPI.get();
```

## World access
```java
RegionisedWorld worldSet = OrbisAPI.get().getRegionisedWorld(Key.key("minecraft", "overworld"));
```

## Register custom flags
> [!IMPORTANT]
> You must register custom flags prior to Orbis' being fully enabled (i.e. before `onEnable()` on Bukkit platforms).
> The flags registry will be frozen once Orbis' has loaded, and you will not be able to add new flags.

Requires Mojang DFU Codec for serialization.
```java
RegistryRegionFlag<Boolean> CAN_FLY = RegistryRegionFlag.<Boolean>builder()
    .key(Key.key("myplugin", "can_fly"))
    .codec(Codec.BOOL)
    .defaultValue(() -> false)
    .description("Whether players can fly in this region")
    .build();
OrbisRegistries.FLAGS.register(CAN_FLY.key(), CAN_FLY);

region.addFlag(CAN_FLY);
region.setFlag(CAN_FLY, true);
```

## Queries
- Regions at a position:
```java
Set<Region> regions = worldSet.query(RegionQuery.Position.builder()
    .position(new Vector3d(-580, 81, -26))
    .build()).result();
```
- Check a flag at a position:
```java
boolean canBreak = worldSet.query(RegionQuery.Position.builder()
        .position(-580, 81, -26))
    .query(RegionQuery.Flag.builder(DefaultFlags.CAN_BREAK))
    .result()
    .orElse(true);
```

## Events
- RegionEnterEvent, RegionLeaveEvent

## Javadocs
- https://repo.empirewar.org/javadoc/snapshots/org/empirewar/orbis/common/latest
