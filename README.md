# Park & Go

A single-player 3D Unity car parking game with three challenges, keyboard driving,
two camera views, parking validation, collision penalties, and local best scores.

## Team and submission

A two-person academic project at Mahindra University.

| Member | Roll number |

| Abhinav Pakanati | SE24UCSE129|
| Neshna Amaram | SE24UCSE076|




## Requirements

- Unity Hub and **Unity Editor 6000.5.9f1**.
- Built-in Render Pipeline and Input Manager (Old), configured in the supplied project.
- A desktop keyboard.
- Windows Build Support only if building the Windows executable.

## Open and play

1. Clone this repository or download and extract it completely.
2. In Unity Hub, choose **Add > Add project from disk** and select the `ParkAndGo`
   folder containing `Assets`, `Packages`, and `ProjectSettings`.
3. Open with your installed **Unity 6000.5.9f1**. The project version now
   matches that editor. Select it in Unity Hub if asked.
4. Let Unity finish importing and compiling. The editor script opens and generates
   a preview of the parking scene on the first import.
5. Open `Assets/ParkAndGo/Scenes/ParkingGame.unity` if needed, then press **Play**.
6. Click a level card and click inside the Game view to give the game keyboard focus.

The complete project is included. All models use Unity primitives and all 15
materials are supplied. No Asset Store purchases or third-party packages are needed.
This project uses the Built-in Render Pipeline and the built-in keyboard input API.

## Controls

| Key | Action |
| --- | --- |
| W / Up | Accelerate forward |
| S / Down | Brake while moving forward, then reverse |
| A / Left, D / Right | Steer |
| Space | Brake and hold still |
| C | Switch follow / overhead camera |
| R | Restart current challenge |
| Escape | Pause / resume |

Steering changes direction when reversing and requires the car to be moving.
The car uses a simplified bicycle steering model and a Rigidbody with horizontal
movement. WheelCollider suspension and engine audio are outside this project's scope.

## Challenges and rules

| Level | Challenge | Time |
| --- | --- | --- |
| First Space | Drive into a bay between two cars | 120 seconds |
| Back It In | Reverse into a bay facing its arrow | 110 seconds |
| Street Side | Parallel park between two cars beside a curb | 100 seconds |

All four car footprint corners must fit inside the green rectangle. Heading must be
within 10 degrees of the white arrow, and speed must remain at or below 0.15 m/s for
two continuous seconds. Leaving the bay, turning away, or moving resets that hold.
Reverse parking checks the final direction. It does not track the entire approach.

Five counted collisions end a run. Impacts below 0.35 m/s are ignored, and impacts
within 0.8 seconds of a counted impact are grouped to prevent repeated contact penalties.
The timer pauses in the pause menu. Running out of time also ends a run.

Score = max(0, 1000 + ceiling(seconds remaining × 10) − collisions × 150).
The highest score for each level is saved locally with PlayerPrefs. Completing either of the first two levels
shows a Next Level button, and all three levels can also be chosen from the main menu.

## Project files

| File | Purpose |
| --- | --- |
| `Assets/ParkAndGo/Scenes/ParkingGame.unity` | Launch scene |
| `Scripts/ParkingGame.cs` | Level layouts, environment, menu, HUD, timer and game states |
| `Scripts/ParkingCar.cs` | Keyboard input, car physics and collision reporting |
| `Scripts/ParkingCamera.cs` | Smooth follow and overhead cameras |
| `Scripts/ParkingRules.cs` | Footprint containment, heading and score calculations |
| `Editor/ParkingProjectTools.cs` | Scene preview, rule checks and optional build command |
| `Resources/Materials/` | Supplied car, road and environment materials |

Paths in the table are relative to `Assets/ParkAndGo` except the full scene path.

The environment is generated from code each time a level starts. The packaged scene
contains the game bootstrap. On first import the editor also saves visible preview
geometry into that scene. Use **Park & Go > Rebuild scene preview** to regenerate it.
Change `BuildChallenge()` in `ParkingGame.cs` to edit permanent obstacle and bay
positions. Changes to the generated preview objects are replaced at Play time.
Edit material assets to change colors. Select the root `Park and Go` object to tune
the parking hold, angle tolerance, allowed speed and collision limit.

## Build a Windows game

1. Install Windows Build Support for your editor through Unity Hub if needed.
2. Open **File > Build Profiles**, select Windows and switch to that platform.
3. Check that `ParkingGame.unity` is included in the scene list. It is preconfigured.
4. Choose **Build** and select an output folder.
5. Keep the generated executable and its accompanying data files together.

An optional editor batch entry point, `ParkingProjectTools.VerifyAndBuild`, checks
the parking calculations and builds to `Builds/Windows/ParkAndGo.exe`.

## Verification and troubleshooting

This edition targets Unity 6000.5.9f1 and uses FindAnyObjectByType for the editor
scene lookup. The files were checked for C# syntax, missing material references, matching script
and scene GUIDs, ZIP integrity, and the mathematical parking cases. Unity was not
available in the creation environment, so editor compilation, live gameplay, visuals,
and a standalone Windows build have not been verified.

After opening the project, run **Park & Go > Verify parking rules**. The Console
should show that all eight checks passed. Then play each level and verify driving,
braking, reversing, collisions, parking, pause/resume, restart and level selection.

- If the editor opens an empty scene, open the supplied `ParkingGame.unity` scene.
- If the scene preview is empty, press Play or use the preview rebuild menu.
- If keyboard input gives an input-system error, set **Edit > Project Settings >
  Player > Other Settings > Active Input Handling** to **Input Manager (Old)** or
  **Both**, then restart the editor when prompted. The supplied project selects Old.
- If materials appear pink after copying assets into another project, open this
  supplied Built-in Render Pipeline project directly. URP conversion is not included.
- If controls do not respond, choose a level, click the Game view, and resume if paused.

## Asset and code provenance

 Unity supplies its underlying primitive meshes, Standard
shader and default GUI resources. No third-party art packs are bundled. See
[ASSET_SOURCES.md](ASSET_SOURCES.md) for construction details and references.
Record actual student changes and testing in the contribution and testing records.


## Script attachment

Only `ParkingGame.cs` needs to be attached manually when recreating the launch scene.
The supplied scene already attaches it to the `Park and Go` root GameObject.

| Script | Object / location | How it is attached |
| --- | --- | --- |
| `ParkingGame.cs` | `Park and Go` root | Already attached in the supplied scene |
| `ParkingCar.cs` | Generated player car | Added by the game code with Rigidbody and BoxCollider |
| `ParkingCamera.cs` | Generated Main Camera | Added and assigned the player target by the game code |
| `ParkingRules.cs` | Static helper in `Scripts` | No GameObject attachment |
| `ParkingProjectTools.cs` | `Assets/ParkAndGo/Editor` | Editor utility; no GameObject attachment |

## Repository contents

| Path | Contents |
| --- | --- |
| `Assets/` | Scene, scripts, material assets and all `.meta` files |
| `Packages/` | Unity package manifest; commit the lock file if Unity generates one |
| `ProjectSettings/` | Editor version, project configuration and build scene settings |
| `docs/` | Report, contribution record and test checklist |
| `README.md` | Setup, controls, architecture and build instructions |
| `ASSET_SOURCES.md` | Asset provenance and construction details |
| `.gitignore` | Excludes generated Unity caches, builds and local IDE files |
| `.gitattributes` | Text line-ending and binary file handling |

Preserve every supplied `.meta` file. Unity uses their GUIDs to connect scripts,
scenes and materials. Do not upload `Library`, `Temp`, `Obj`, `Logs`, `UserSettings`
or generated build directories. The full source is included; a prebuilt executable
is not included.
