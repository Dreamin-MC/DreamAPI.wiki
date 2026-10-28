# 🎬 Animation Module (`dreamapi-animation`)

The `animation` module provides a timeline sequencer for building in-game cutscenes, smooth camera tracks, cinematic fly-throughs, and coordinated audiovisual sequences for players.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-animation:0.6.0")
```

---

## 🎥 `AnimationService` Overview

```java
import fr.dreamin.dreamapi.api.animation.service.AnimationService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var animationService = DreamPlugin.getService(AnimationService.class);
```

---

## 🎞️ Building a Cinematic Sequence

Sequence camera movements, sound triggers, and title cards along a tick-based timeline:

```java
import fr.dreamin.dreamapi.api.animation.builder.CutsceneBuilder;
import fr.dreamin.dreamapi.api.animation.model.Cutscene;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.Sound;

final Cutscene bossIntroCutscene = CutsceneBuilder.create("boss_intro")
    .freezePlayer(true)
    .spectatorMode(true)
    .atTick(0, frame -> {
        frame.cameraLocation(startCameraLocation);
        frame.playTitle(Component.text("THE ANCIENT DRAGON", NamedTextColor.RED));
        frame.playSound(Sound.ENTITY_ENDER_DRAGON_GROWL, 1.0f, 0.8f);
    })
    .atTick(40, frame -> {
        frame.cameraPanTo(arenaOverviewLocation, 60 /* durationTicks */);
    })
    .atTick(120, frame -> {
        frame.playTitle(Component.text("PREPARE FOR BATTLE!", NamedTextColor.GOLD));
        frame.playSound(Sound.UI_TOAST_CHALLENGE_COMPLETE, 1.0f, 1.0f);
    })
    .onComplete(player -> {
        player.sendMessage(Component.text("Fight for your life!", NamedTextColor.YELLOW));
    })
    .build();

// Play cutscene for a player
animationService.play(player, bossIntroCutscene);
```

---

## ⏹️ Controlling Playback

```java
// Check if player is currently in a cutscene
if (animationService.isPlaying(player)) {
    // Abort cutscene early and restore player state
    animationService.stop(player);
}
```
