# 👤 Skin Module (`dreamapi-skin`)

The `skin` module provides asynchronous skin fetching, caching, and profile application from Mojang API and Mineskin, allowing plugins to change player skins, render custom skins on NPCs, and generate custom skulls without blocking server threads.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-skin:0.6.0")
```

---

## 🎭 `SkinService` Overview

```java
import fr.dreamin.dreamapi.api.skin.service.SkinService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var skinService = DreamPlugin.getService(SkinService.class);
```

---

## 🌐 Fetching Skins Asynchronously

Fetch skin texture value and cryptographic signature by username, UUID, or Mineskin ID:

```java
import fr.dreamin.dreamapi.api.skin.model.Skin;
import java.util.UUID;

// Fetch by player name
skinService.fetchSkinAsync("Notch").thenAccept(skinOpt -> {
    skinOpt.ifPresent(skin -> {
        getLogger().info("Texture: " + skin.getValue());
        getLogger().info("Signature: " + skin.getSignature());
    });
});

// Fetch by UUID
skinService.fetchSkinAsync(UUID.fromString("069a79f4-44e9-4726-a5be-fca90e38aaf5"));
```

---

## 🔄 Applying Skins to Players & NPCs

Apply skin data to living players or fake entity NPCs:

```java
skinService.fetchSkinAsync("Dream").thenAccept(skinOpt -> {
    skinOpt.ifPresent(skin -> {
        // Applies texture and triggers player refresh packets
        skinService.applySkin(player, skin);
        player.sendMessage(Component.text("Your skin has been transformed!"));
    });
});
```

---

## 💀 Custom Skull Textures

Generate custom skull items directly from a `Skin` object or Base64 value:

```java
import org.bukkit.inventory.ItemStack;

final ItemStack customSkull = skinService.createSkull(skin);
player.getInventory().addItem(customSkull);
```

---

## ⚡ Caching & Rate-Limiting Protection

`SkinService` maintains an in-memory and persistent SQLite/file cache for resolved skins, preventing Mojang API 429 rate-limiting penalties during server spikes.
