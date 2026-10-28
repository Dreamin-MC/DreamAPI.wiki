# 🌐 Lang Module (`dreamapi-lang`)

The `lang` module provides internationalization (i18n) and localization (l10n) powered by Kyori Adventure Components and multi-locale JSON translation bundles.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-lang:0.6.0")
```

---

## 📖 `LangService` Overview

```java
import fr.dreamin.dreamapi.api.lang.service.LangService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;
import java.util.Locale;

final var langService = DreamPlugin.getService(LangService.class);
```

---

## 📂 Translation Files Structure

Store translation keys in your plugin's resources under `lang/`:

`resources/lang/en_US.json`:
```json
{
  "welcome.message": "<gold>Welcome, <yellow>{player}</yellow> to the server!</gold>",
  "error.no_permission": "<red>You lack permission: <dark_red>{perm}</dark_red></red>",
  "coins.balance": "<gray>Your balance: <green>{amount} coins</green></gray>"
}
```

`resources/lang/fr_FR.json`:
```json
{
  "welcome.message": "<gold>Bienvenue, <yellow>{player}</yellow> sur le serveur !</gold>",
  "error.no_permission": "<red>Vous n'avez pas la permission : <dark_red>{perm}</dark_red></red>",
  "coins.balance": "<gray>Votre solde : <green>{amount} pièces</green></gray>"
}
```

---

## 💬 Sending Localized Messages

Messages automatically resolve using the player's client language setting with fallback to `en_US`:

```java
import net.kyori.adventure.text.Component;
import java.util.Map;

// Send localized message formatted with MiniMessage tags
langService.send(player, "welcome.message", Map.of("player", player.getName()));

// Retrieve as an Adventure Component directly
Component balanceComponent = langService.getComponent(player, "coins.balance", Map.of("amount", "1,500"));
player.sendMessage(balanceComponent);
```

---

## 🔄 Live Locale Switching

Allow players to manually override their language preference:

```java
langService.setPlayerLocale(player.getUniqueId(), Locale.FRENCH);
```

---

## 🛠️ Administration Commands

- `/lang` (`LangCmd`): Reloads language JSON files on the fly and tests translations across different locales.
