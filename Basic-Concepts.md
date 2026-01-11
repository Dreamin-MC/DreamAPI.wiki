# 🧠 Basic Concepts

Understanding these core concepts will help you make the most of **DreamAPI**.

---

## Architecture Overview

DreamAPI follows a **modular architecture** with clear separation of concerns:

```
┌─────────────────────────────────────┐
│         Your Plugin                 │
├─────────────────────────────────────┤
│       plugin-base (DreamPlugin)     │
├─────────────────────────────────────┤
│         core (Implementations)      │
├─────────────────────────────────────┤
│       api (Interfaces & Builders)   │
├─────────────────────────────────────┤
│         Paper API 1.21.10+          │
└─────────────────────────────────────┘
```

---

## Module System

### API Module
- Pure **interfaces** and **abstractions**
- Contract definitions for all features
- Used by library consumers

### Core Module
- **Implementations** of API contracts
- Paper-specific code
- Internal logic and managers
- Not directly used by consumers

### Plugin-Base Module
- **DreamPlugin** base class
- Lifecycle management
- Service registration
- Command/event registration

---

## DreamPlugin Lifecycle

```java
public class MyPlugin extends DreamPlugin {

    // 3. Main enable
    @Override
    public void onDreamEnable() {
        // Register commands, events, etc.
    }

    // 5. Disable
    @Override
    public void onDreamDisable() {
        // Cleanup resources
    }
}
```

---

## Service System

Services are **singleton components** with dependency injection:

### Creating a Service

```java
public interface PlayerDataService {
  void savePlayer(Player player);
}
```

```java
@Inject
@DreamAutoService(PlayerDataService.class)
public class PlayerDataServiceImpl implements DreamService, PlayerDataService {

  private final @NotNull DatabaseService database;

  public PlayerDataServiceImpl(final @NotNull DatabaseService database) {
    this.database = database;
  }

  @Override
  public void savePlayer(Player player) {
    // Service logic
  }

}
```

### Registering a Service

The service is auto register with the annotation `@DreamAutoService`

### Using a Service

```java
PlayerDataService dataService = getService(PlayerDataService.class);
dataService.savePlayer(player);
```

---

## Builder Pattern

DreamAPI uses **builders** extensively for clean, fluent APIs:

### Item Builder Example

```java
ItemStack item =  Items.of(Material.DIAMOND_SWORD)
    .setName(Component.text("Excalibur"), NamedTextColor.GREEN)
    .setLore(
      Component.empty(),
      Component.text("The best sword", NamedTextColor.GOLD)
    )
    .addEnchant(Enchantment.SHARPNESS, 5)
    .setUnbreakable(true)
    .setEnchantGlint(true)
    .build();
```

### GUI Builder Example

```java
Gui gui = Gui.builder()
  .setStructure(
    ". . . . . . . . .",
    ". . A . B . C . .",
    ". . . . . . . . ."
  )
  .addIngredient('A', new AbstractItem() {
    @Override
    public @NotNull ItemProvider getItemProvider(@NotNull Player player) {
      return new ItemBuilder(Material.DIAMOND)
        .setName(Component.text("Diamond", NamedTextColor.BLUE))
        .setLore(
          Component.empty(),
          Component.text("Price: 100 coins", NamedTextColor.GRAY)
        )
        .toGuiItem();
    }

    @Override
    public void handleClick(@NotNull ClickType clickType, @NotNull Player player, @NotNull Click click) {
      player.sendMessage(Component.text("You clicked on diamond"));
    }
  })
  .addIngredient('B', new AbstractItem() {
    @Override
    public @NotNull ItemProvider getItemProvider(@NotNull Player player) {
      return new ItemBuilder(Material.EMERALD)
        .setName(Component.text("Emerald", NamedTextColor.GREEN))
        .setLore(
          Component.empty(),
          Component.text("Price: 50 coins", NamedTextColor.GRAY)
        )
        .toGuiItem();
    }

    @Override
    public void handleClick(@NotNull ClickType clickType, @NotNull Player player, @NotNull Click click) {
      player.sendMessage(Component.text("You clicked on emerald"));
    }
  })
  .addIngredient('C', new AbstractItem() {
    @Override
    public @NotNull ItemProvider getItemProvider(@NotNull Player player) {
      return new ItemBuilder(Material.GOLD_INGOT)
        .setName(Component.text("Gold Ingot", NamedTextColor.GOLD))
        .setLore(
          Component.empty(),
          Component.text("Price: 25 coins", NamedTextColor.GRAY)
        )
        .toGuiItem();
    }

    @Override
    public void handleClick(@NotNull ClickType clickType, @NotNull Player player, @NotNull Click click) {
      player.sendMessage(Component.text("You clicked on gold ingot"));
    }
  })
  .build();
```

---

## Event System

DreamAPI extends Bukkit's event system with custom events:

### Listening to Events

```java
@EventHandler
public void onCustomEvent(CuboidEnterEvent event) {
  Player player = event.getPlayer();
  player.sendMessage(Component.text("You enter to the cuboid", NamedTextColor.GREEN));
}
```

### Firing Custom Events

```java
if (!new CuboidEnterEvent(player, cuboid).callEvent()) {
    // Handle cancellation
}
```

---

## Configuration System

Type-safe configuration management:

Model of the content in the json file.
```java
@Getter
@NoArgsConstructor
public final class Codex {
  private API api;
  private Location lobby;
  private SkinRegistry skin;

  public record API(@NotNull String URL, @NotNull String key) {}
  public record SkinRegistry(@NotNull Skin slender, @NotNull Skin survivor, @NotNull Skin shop) {}
}
```

### Loading Config

If the configuration file is called `config.json`, you just need to do the following:

```java
Configurations.loadConfig(this.plugin, Codex.class);
```

Otherwise, you must give it tge file name.

```java
Configurations.loadConfig(this.plugin, "conf.json", Codex.class);
```

The function loadConfig return a new instance of Codex.class with all values in your json file.


## Database Abstraction

Unified interface for different databases:

### Setup Connection :


#### Mysql
```java
MysqlManager mysql = new MysqlManager(
  label,
  host,
  port,
  database,
  username,
  password
)
```

#### Postgres

```java
PostgresManager postgres = new PostgresManager(
  label,
  host,
  port,
  database,
  username,
  password
)
```

If you want it's possible to save the manager on the pool with :

```java
SqlPool.register(mysql | postgres)
```

If you want to get the sql manager juste get with a label.

```java
MysqlManager mysqlManager = (MysqlManager) SqlPool.get(label);
```

### Execute Queries

```java
// Sync query
ResultSet rs = db.query("SELECT * FROM players WHERE uuid = ?", uuid);

// Async query
db.queryAsync("SELECT * FROM players", resultSet -> {
    // Handle results on async thread
}).thenRun(() -> {
    // Callback on main thread
});
```

---

## Command Framework

Annotation-based command system:

### Command Structure

```java
@DreamCmd
public final class GUICmd {

  @CommandDescription("Open a test GUI")
  @CommandMethod("gui test")
  private void test(CommandSender sender) {
    if (!(sender instanceof Player player)) return;

    new TestGUI().open(player);
  }

}

```

---

## Best Practices

### ✅ Do's

- Use builders for complex objects
- Inject dependencies via services
- Handle errors gracefully
- Clean up resources in onDisable()
- Use async for I/O operations
- Cache frequently accessed data

### ❌ Don'ts

- Don't block the main thread
- Don't create new instances repeatedly
- Don't ignore exceptions
- Don't hard-code values
- Don't forget to unregister listeners
- Don't perform I/O synchronously

---

## Next Steps

- 🎨 Explore specific [API Modules](Home#api-modules)
- 💡 Read [Best Practices](Best-Practices)
- 📚 Check [Integration Examples](Integration-Examples)
