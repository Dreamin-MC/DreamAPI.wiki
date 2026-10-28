# 🚀 Quick Start Guide

Get up and running with **DreamAPI** in minutes!

---

## Your First DreamAPI Plugin

### Step 1: Create Plugin Class

Extend `DreamPlugin` instead of `JavaPlugin`:

```java
package com.example.myplugin;

import fr.dreamin.dreamapi.plugin.DreamPlugin;

public class MyPlugin extends DreamPlugin {

    @Override
    public void onDreamEnable() {
        getLogger().info("MyPlugin enabled with DreamAPI!");
    }

    @Override
    public void onDreamDisable() {
        getLogger().info("MyPlugin disabled!");
    }
}
```

> 💡 **Tip**: Use `onDreamEnable()` instead of `onEnable()` for better lifecycle management.

---

### Step 2: Create plugin.yml or paper-plugin.yml

```yaml
name: MyPlugin
version: 1.0.0
main: com.example.myplugin.MyPlugin
api-version: '1.21'
```

---

## Creating a Simple Command

### Using Command API

```java
import cloud.commandframework.annotations.CommandDescription;
import cloud.commandframework.annotations.CommandMethod;
import cloud.commandframework.annotations.CommandPermission;
import net.kyori.adventure.text.Component;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;

public class HelloCommand {

  @CommandDescription("Hello cmd")
  @CommandMethod("hello")
  @CommandPermission("myplugin.hello")
  private void onHello(CommandSender sender) {
    if (!(sender instanceof Player player)) {
      sender.sendMessage(Component.text("This command is for players only!"));
    }
    else {
      player.sendMessage(Component.text("Hello" + player.getName() + "!"));
    }
  }
}
```

### Register the Command

```java
@Override
public void onDreamEnable() {
    registerCommand(new HelloCommand());
}
```

It is possible to register a command with the `@DreamCmd` annotation at the top of the cmd class.

```java
@DreamCmd
public class HelloCommand {
}
```

---

## Creating a Simple GUI

### Using GUI API

```java
import fr.dreamin.dreamapi.core.gui.GuiInterface;
import fr.dreamin.dreamapi.core.item.builder.ItemBuilder;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.event.inventory.ClickType;
import org.jetbrains.annotations.NotNull;
import xyz.xenondevs.invui.Click;
import xyz.xenondevs.invui.gui.Gui;
import xyz.xenondevs.invui.item.AbstractItem;
import xyz.xenondevs.invui.item.ItemProvider;

public class ShopGUI implements GuiInterface {

  @Override
  public Component name(@NotNull Player player) {
    return Component.text("Shop Menu");
  }

  @Override
  public Gui guiUpper(@NotNull Player player) {
    return Gui.builder()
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
  }

}

```

### Open GUI

```java
new ShopGUI().open(player);
```

---

## Working with Items

### Create Custom Items

```java
import fr.dreamin.dreamapi.api.item.ItemBuilder;

ItemStack customSword = new ItemBuilder(Material.DIAMOND_SWORD)
  .setName(Component.text("Legendary Sword", NamedTextColor.GOLD))
  .setLore(
    Component.empty(),
    Component.text("Power: +50", NamedTextColor.GRAY),
    Component.text("Speed: -10", NamedTextColor.GRAY)
  )
  .setEnchantGlint(true)
  .build();

player.getInventory().addItem(customSword);
```

---

## Using Services

### Create a Service

```java
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public interface EconomyService {

  int getBalance(final @NotNull Player player);

  void setBalance(final @NotNull Player player, int amount);

  boolean withdraw(final @NotNull Player player, int amount);

}

```

```java
import fr.dreamin.dreamapi.api.services.DreamAutoService;
import fr.dreamin.dreamapi.api.services.DreamService;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

import java.util.HashMap;
import java.util.Map;
import java.util.UUID;

@DreamAutoService(EconomyService.class)
public final class EconomyServiceImpl implements DreamService, EconomyService {

  private final @NotNull Map<UUID, Integer> balances = new HashMap<>();

  // ##############################################################
  // ---------------------- SERVICE METHODS -----------------------
  // ##############################################################

  @Override
  public int getBalance(@NotNull Player player) {
    return this.balances.getOrDefault(player.getUniqueId(), 0);
  }

  @Override
  public void setBalance(@NotNull Player player, int amount) {
    this.balances.put(player.getUniqueId(), amount);
  }

  @Override
  public boolean withdraw(@NotNull Player player, int amount) {
    int current = getBalance(player);
    if (current >= amount) {
      setBalance(player, current - amount);
      return true;
    }
    return false;
  }

}
```

### Register and Use Service

The service is auto register with `@DreamAutoService`.

```java
@Override
public void onDreamEnable() {
    // Use service
    EconomyService economy = getService(EconomyService.class);
    economy.setBalance(player, 1000);
}
```

---

## Complete Example

Here's a complete plugin combining everything:

```java
public class MyPlugin extends DreamPlugin {

    @Override
    public void onDreamEnable() {
        // Register commands
        registerCommand(new ShopCommand(this));
        registerCommand(new BalanceCommand(getService(EconomyService.class)));

        getLogger().info("MyPlugin enabled successfully!");
    }

    public void openShop(Player player) {
        new ShopGUI().open(player);
    }
}
```

---

## Next Steps

Now that you have the basics, explore these topics:

- 📚 [Basic Concepts](Basic-Concepts) — Understand DreamAPI architecture
- 🏛️ [Architecture & Modules](Architecture-and-Modules) — Deep dive into the 21 library modules
- 🎨 [GUI Framework](Gui) — Advanced GUI creation with pagination and filtering
- ⚙️ [Core Engine](Core) — Lifecycle, scheduling, and inversion of control
- 📦 [Installation & JitPack](Installation-and-JitPack) — Multi-module dependency management

---

## Need Help?

- 💬 Join our [Discord](https://discord.dreamin.fr)
- 🐛 Report issues on [GitHub Issues](https://github.com/Dreamin-MC/DreamAPI/issues)

