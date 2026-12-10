# Features

What the Omnitrix firmware does, based on the ESP32-C3 sketch. Controls use the dial (three Hall sensors) and three buttons: **A**, **B** and **C**.

## At a glance

- Turn the dial to browse through 63 alien icons, then press **C** to transform
- Secret **Overdrive** mode with a random alien spin and a hidden Alien X
- Idle screens: Omnitrix animation, clock and date, animated robo-eyes, and a built-in game
- Clock and date that you can set on the watch itself
- Deep sleep with a deliberate wake-up sequence
- LED feedback that changes with each mode

## Controls

| Input | What it does |
| --- | --- |
| Turn the dial | Browse aliens, or switch idle screens |
| **A + B** together, short press (idle) | Open alien selection |
| **A + B** together, hold 5 s (idle) | Go to deep sleep |
| **A** then **B**, or **B** then **A**, within 0.3 s (selection) | Enter Overdrive mode |
| **C** (selection) | Transform into the chosen alien |
| **C** (Overdrive) | Transform into the current alien |
| Hold **C** 1.5 s (Overdrive) | Unlock Alien X |
| Hold **C** 0.8 s (on the clock screen) | Set time and date |
| **A** (clock or eyes screen) | Return to the Omnitrix screen |

## Modes

### Idle screens

The watch starts on the Omnitrix screen: chevron lines framing a dark display. Each turn of the dial moves to the next screen:

1. **Omnitrix screen:** the default look with the chevron animation.
2. **Clock:** large `HH:MM:SS` with the date underneath, shown with an animated entry.
3. **Robo-eyes:** animated eyes that blink and look around on their own, using the FluxGarage RoboEyes library.
4. **Game:** Asteroid Blaster, described below.

### Alien selection

Press **A + B** briefly from the idle screen to open selection. A particle-field background drifts behind the alien icon, and the chevron lines slide open. Turning the dial steps through the aliens in either direction, and the direction follows the order the three Hall sensors trigger. Press **C** to transform.

The sketch has a 63-slot alien registry covering the original series, Alien Force, Ultimate Alien and Omniverse. One slot, Alien X, is hidden from the dial, so 61 aliens are selectable.

### Transformed

After transforming, the chevron lines close in with a short animation and the screen turns solid white for 30 seconds. When the time is up, the recharge LED runs a fade-and-pulse timeout effect and the watch drops back to the idle screen.

### Overdrive

From selection, press **A** then **B** (or **B** then **A**) quickly to enter Overdrive. The display shows the animated Omnitrix ring, spokes and core with a particle field on top, and the LEDs go brighter.

From Overdrive you can:

- **Turn the dial** to start the randomizer. The aliens spin for 1.5 seconds, then lock on a random one. Press **C** to transform.
- **Press C** to transform into the current alien without spinning.
- **Hold C for 1.5 seconds** to unlock the hidden Alien X, then press **C** to transform. Pressing A+B together in Overdrive does the same.

### Set time and date

Hold **C** for 0.8 seconds on the clock screen to enter time set. Fields are edited in this order: hours, minutes, seconds, day, month, year. The active field blinks while the clock keeps running.

| Button | Action |
| --- | --- |
| **A** | +1 (wraps around) |
| **B** | -1 (wraps around) |
| **C** | Next field; confirms after the year |

Time and date are kept in the ESP32's RTC memory, so no separate clock module is needed.

### Asteroid Blaster (mini-game)

A small shooter on the idle game screen.

- Move the ship by holding **A** or **B**. **Bullets fire automatically.**
- Small asteroids fall continuously, and every hit scores a point.
- A huge asteroid sometimes appears. It takes 10 hits to destroy and is worth 15 points.
- Explosion animations, a live score, and a best score for the current session.
- Press **C** to start, and to play again after game over.

While the game screen is active, A, B and C are used for the game. Turn the dial to leave it.

## Power and sleep

- **Sleep:** hold **A + B** for 5 seconds on an idle screen to enter deep sleep.
- **Wake:** press **B**, then **A** within 2 seconds, then hold both for 5 seconds. Letting go early sends the watch straight back to sleep, so it can't wake by accident in a bag or pocket.
- Battery power comes from a LiPo via a TP4056 charger, switched with a slide switch. See [electronics](electronics/README.md).

## LED feedback

One RGB LED on two PWM pins gives feedback for each mode: a dim glow when idle, brighter in selection and Overdrive, full brightness once transformed, and a fade-and-pulse sequence when the transformation times out.

## Display

- 0.96" 128×64 SSD1306 OLED over I2C
- Every alien is a 128×64 monochrome bitmap converted with image2cpp
- The alien artwork is third-party and is not included in this repository (see the README disclaimer)
