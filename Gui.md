# 🖥️ GUI Module (`dreamapi-gui`)

The `gui` module provides an advanced inventory user interface framework built on top of [InvUI](https://github.com/NichtStudioCode/InvUI). It supports paginated item lists, multi-criteria filtering, search boxes, and deterministic back-navigation history through `GuiService`.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-gui:0.6.0")
```

---

## 🗂️ Core Concepts: `GuiInterface` and `GuiService`

In DreamAPI, custom menus extend `fr.dreamin.dreamapi.api.gui.model.GuiInterface`. When a menu opens:
1. `createWindowBuilder(player)` initializes an InvUI window.
2. Window options (title supplier, visualizers, click handlers) are bound.
3. A `GuiWindowOpenEvent` fires.
4. On open, `GuiService.recordOpen(player, gui)` pushes the session to the player's history deque.
5. On close, `GuiService.recordClose(player, gui, reason)` closes the session.

---

## 🏗️ Creating a Custom Menu

```java
package com.example.plugin.gui;

import fr.dreamin.dreamapi.api.gui.model.GuiInterface;
import fr.dreamin.dreamapi.api.item.ItemBuilder;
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

public final class ServerNavigatorGUI extends GuiInterface {

    @Override
    public Component name(@NotNull final Player player) {
        return Component.text("Realm Navigator", NamedTextColor.DARK_PURPLE);
    }

    @Override
    public Gui guiUpper(@NotNull final Player player) {
        return Gui.builder()
            .setStructure(
                "# # # # # # # # #",
                "# . S . L . A . #",
                "# # # # # # # # #"
            )
            .addIngredient('#', new ItemBuilder(Material.PURPLE_STAINED_GLASS_PANE).setName(Component.empty()).toGuiItem())
            .addIngredient('S', new AbstractItem() {
                @Override
                public @NotNull ItemProvider getItemProvider(@NotNull Player player) {
                    return new ItemBuilder(Material.NETHER_STAR)
                        .setName(Component.text("Survival Realm", NamedTextColor.GREEN))
                        .toGuiItem();
                }

                @Override
                public void handleClick(@NotNull ClickType clickType, @NotNull Player player, @NotNull Click click) {
                    player.sendMessage(Component.text("Connecting to Survival...", NamedTextColor.GREEN));
                    player.closeInventory();
                }
            })
            .build();
    }
}
```

Opening the menu is as simple as:
```java
new ServerNavigatorGUI().open(player);
```

---

## 📜 Paginated & Filterable Menus (`FilterablePagedGuiBuilder`)

For menus with large collections of items (shops, auction houses, quest logs), `FilterablePagedGuiBuilder` manages pagination buttons and search filters automatically:

```java
import fr.dreamin.dreamapi.api.gui.builder.FilterablePagedGuiBuilder;
import fr.dreamin.dreamapi.api.item.ItemBuilder;
import org.bukkit.Material;

final var pagedMenu = FilterablePagedGuiBuilder.create()
    .title("Auction Browser")
    .pageSize(28)
    .addCategory("Weapons", item -> item.getType().name().endsWith("_SWORD"))
    .addCategory("Armor", item -> item.getType().name().endsWith("_CHESTPLATE"))
    .previousPageItem(new ItemBuilder(Material.ARROW).setName(Component.text("Previous Page")).build())
    .nextPageItem(new ItemBuilder(Material.SPECTRAL_ARROW).setName(Component.text("Next Page")).build())
    .populate(availableAuctionItems)
    .build();

pagedMenu.open(player);
```

---

## 🔙 History & Back Navigation

`GuiService` maintains a navigation stack per player:
- `getPreviousGui(UUID playerId)`: Returns the GUI previously opened by the player before the current session.
- Back button components can call `getPreviousGui` to navigate back dynamically without hardcoding parent menu instances.

```java
final var previous = guiService.getPreviousGui(player.getUniqueId());
if (previous != null) {
    previous.open(player);
}
```

---

## 🛠️ Administration Commands

- `/gui` (`GUICmd`): In-game administration command to preview, inspect, or reload registered plugin GUIs.
