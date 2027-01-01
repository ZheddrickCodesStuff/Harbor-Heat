# Harbor Heat

**An open-city crime game for Android.**

Harbor Heat is an original open-city game built in Java using OpenGL ES 2.0. Explore a large city, drive different vehicles, take on jobs, race, complete story missions, and play with friends over a local network.

## Features

- **Open city:** Explore Downtown, Midtown, Palm Heights, Ironworks, The Docks, Central Park, Sunset Beach, Harbor Field and Greenacre Farms.
- **Story mode:** Play through 10 chapters featuring driving, collecting and tailing missions. Progress and cash save automatically.
- **Free roam:** Explore the city without story missions, earn money through jobs and build your garage.
- **LAN multiplayer:** Play with 2–8 players on the same Wi-Fi network or mobile hotspot.
- **Vehicles:** Drive cars, motorcycles, boats and light aircraft.
- **Jobs:** Work as a taxi driver, pizza delivery driver, garbage collector, paramedic, bus driver or firefighter.
- **Racing:** Compete against rivals at multiple race locations.
- **Police system:** Get wanted, evade police and try not to get busted.
- **Dynamic world:** Experience a day-and-night cycle, changing weather, traffic and pedestrians.
- **Music and sound:** Enjoy in-game music, vehicle sounds and other effects.
- **Customization:** Choose from built-in character skins or import your own.

## Game modes

### Story
Complete 10 chapters of missions involving driving, collecting and tailing. Your progress and cash are saved automatically.

### Free Roam
Explore the city at your own pace. Take jobs, visit dealerships, race, and discover the map.

### LAN Co-op
Connect with other players on the same local network. Host a game or join an available session. Multiplayer supports both the escape objective and free-roam sessions.

For the escape objective, players work together to find and fit five boat parts, then reach the boat. Players who escape can spectate until the session is complete.

## Jobs

Find job depots around the city and start working. Available jobs include:

- Taxi Driver
- Pizza Delivery
- Garbage Collector
- Paramedic
- Bus Driver
- Firefighter

## Vehicles and activities

- Buy vehicles at dealerships and keep them in your garage.
- Take part in races at different locations.
- Ride motorcycles and fly light aircraft.
- Explore the city by road, water or air.
- Use the map to find locations and set destinations.

## Controls

Harbor Heat supports touch controls, keyboard and mouse, and compatible game controllers.

### Touch
- **On foot:** Use the left side of the screen to move and drag on the right side to look around.
- **Driving:** Use the left stick to steer and the on-screen buttons to accelerate, brake, drift and exit.
- Use the camera button to switch between first-person and third-person views.
- Use the pause button to open the menu.

### Keyboard and mouse

| Input | Action |
|---|---|
| W, A, S, D or arrow keys | Move / drive |
| Mouse | Look around |
| Left click or J | Punch |
| E or F | Enter / exit vehicle |
| Space | Drift |
| Shift | Walk slowly |
| V, C or middle click | Change camera view |
| Esc or P | Open menu |
| M | Open map |
| H | Honk |

Menus can be controlled with the mouse or arrow keys and Enter. Click inside the game window to capture the mouse.

### Xbox 360 controller

| Button | Action |
|---|---|
| Left stick | Move / steer |
| Right stick | Look around |
| RT / LT | Accelerate / brake and reverse |
| A | Punch |
| X | Punch |
| RB | Drift |
| Y | Enter / exit vehicle |
| Back | Change camera view |
| Start | Open menu |
| D-pad | Navigate menus |
| B | Go back in menus |

Controller mappings may vary with other compatible controllers.

## Multiplayer setup

1. Connect all devices to the same Wi-Fi network or mobile hotspot.
2. Open **Play Multiplayer**.
3. One player selects **Host Game**.
4. Other players select **Find Games**, or use **Join by Address** with the host's address.
5. Make sure everyone is running the same game build.

The LAN multiplayer protocol can change between builds. Players should use matching builds to avoid connection or synchronization problems.

## Settings

Adjust the graphics and performance options to suit your device. Available settings include:

- Graphics quality presets
- Resolution
- View distance
- Traffic distance
- Shadows
- Clouds
- FPS counter
- Camera speed
- Music volume
- Streamer-safe music mode

## Character skins

Open **Skins** from the main menu to choose from the built-in character looks or import a custom skin.

Custom skins should be PNG images sized **64×64** or **64×32** pixels.

## Building from source

### Requirements

- Android Studio, or a command-line Android build environment
- JDK 17
- Android SDK 35

### Android Studio

1. Clone or download this repository.
2. Open the project folder in Android Studio.
3. Allow Gradle to sync.
4. Connect an Android device or start an emulator.
5. Press **Run** to build and launch the game.

### Command line

Set your `ANDROID_HOME` environment variable to your Android SDK location, then run:

```bash
./gradlew assembleDebug
```

On Windows:

```bat
gradlew.bat assembleDebug
```

The debug APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Project structure

```text
HarborHeat/
├── app/
│   └── src/
│       └── main/
│           ├── java/com/harborheat/
│           ├── assets/
│           ├── res/
│           └── AndroidManifest.xml
├── skins/
├── build.gradle
├── settings.gradle
└── README.md
```

## Contributing

Bug reports, suggestions and improvements are welcome. When reporting a problem, include:

- What you were doing when it happened
- What you expected to happen
- What actually happened
- Your device model and Android version
- Any relevant error messages or screenshots

Please test changes before submitting them.

## License

No license has been specified yet. Unless a license is added to this repository, the project should be treated as all rights reserved. Please do not assume that you have permission to redistribute or reuse its code or assets.

---

**Harbor Heat** — Explore the city. Make your own way.
