# ✨ Particle Module (`dreamapi-particle`)

The `particle` module provides a mathematical geometry and animation engine for creating particle effects, parametric shapes (circles, helixes, spheres), vector-based morphing transitions, and smooth interpolations.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-particle:0.6.0")
```

---

## 📐 Shape Generation & Rendering

Render complex mathematical shapes using Bukkit and Paper particle packets:

```java
import fr.dreamin.dreamapi.api.particle.ParticleShape;
import org.bukkit.Location;
import org.bukkit.Particle;
import org.bukkit.Color;

final Location center = player.getLocation();

// Create a glowing particle circle
final var circle = ParticleShape.circle()
    .radius(3.5)
    .points(72)
    .particle(Particle.DUST)
    .dustOptions(new Particle.DustOptions(Color.fromRGB(0, 255, 255), 1.2f))
    .build();

circle.display(center);
```

---

## 🌀 Morph Transitions (`ParticleShapeMorph` & `ParticleChainMorph`)

Animate particles transitioning smoothly between two or more geometric shapes:

```java
import fr.dreamin.dreamapi.api.particle.morph.ParticleShapeMorph;
import fr.dreamin.dreamapi.api.interpolation.InterpolationType;

final var morph = new ParticleShapeMorph(circleShape, starShape)
    .durationTicks(60)
    .interpolation(InterpolationType.EASE_IN_OUT_CUBIC)
    .onStep((step, location) -> {
        location.getWorld().spawnParticle(Particle.FIREWORK, location, 1, 0, 0, 0, 0);
    })
    .onComplete(() -> {
        player.sendMessage(Component.text("Morph sequence completed!"));
    });

morph.start();
```

---

## 📈 `Interpolation` & Easing Curves

The `particle` module contains the `Interpolation` and `InterpolationType` utilities for smooth physical curves:

- `LINEAR`: Uniform rate of change.
- `EASE_IN_QUAD` / `EASE_OUT_QUAD`: Quadratic acceleration/deceleration.
- `EASE_IN_OUT_CUBIC`: Smooth slow start and finish with fast middle.
- `BOUNCE`: Elastic overshoot and recoil.

```java
import fr.dreamin.dreamapi.core.interpolation.Interpolation;
import fr.dreamin.dreamapi.api.interpolation.InterpolationType;

// Calculate easing progress factor between 0.0 and 1.0
double easedProgress = Interpolation.calculate(InterpolationType.EASE_OUT_BOUNCE, currentStep / totalSteps);
```

---

## 🌪️ Helical & Helix Animations

```java
import fr.dreamin.dreamapi.api.particle.ParticleAnimation;

final var helix = ParticleAnimation.helix()
    .radius(2.0)
    .height(4.0)
    .rotations(3)
    .particle(Particle.END_ROD)
    .build();

helix.play(player.getLocation());
```
