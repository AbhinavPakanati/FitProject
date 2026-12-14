# Asset sources and construction

The underlying cube, cylinder, and sphere meshes,
Standard shader, and default GUI font/skin come from Unity itself. These are simple
stylized models assembled in C# using `GameObject.CreatePrimitive()`.

| Asset | Source and how it was made | Code location in ParkingGame.cs |
| --- | --- | --- |
| Player car | Custom arrangement of scaled cubes for body, cabin, roof, lights and bumpers, with four rotated cylinders for wheels | `MakeCar()` |
| Parked cars | The same custom car arrangement with blue or red materials and static collision boxes | `MakeCar()` |
| Road / parking lot | A wide, flattened cube with a custom dark asphalt color | `BuildEnvironment()` |
| Lane markings | Thin white cubes repeated along the road | `BuildEnvironment()` |
| Parking bay | A flattened green cube, thin mint-colored boundary cubes and three white cubes forming an arrow | `MakeBay()` |
| Curbs / barriers | Long narrow cubes with a concrete-colored material | `BuildEnvironment()` and `BuildChallenge()` |
| Orange bollards | Cylinder posts with white cylinder bands and flattened cube bases | `Cone()` |
| Trees | Cube trunks and scaled sphere crowns | `Tree()` |
| Buildings | Scaled cubes with narrow colored cubes for window bands | `BuildEnvironment()` |
| Lamp posts | Tall narrow cubes with flat cubes at the top | `BuildEnvironment()` |
| Grass | A large flattened cube with a green material | `BuildEnvironment()` |
| Sky | A solid camera background color with matching distance fog | `BuildCamera()` and `BuildEnvironment()` |
| Materials | Fifteen custom `.mat` assets using Unity's built-in Standard shader and chosen color / smoothness values | `Resources/Materials/` |
| Menus / HUD | Custom layout and text using Unity IMGUI, its default font/skin, and solid-color rectangles | `OnGUI()` and drawing methods |
| Lighting | A Unity directional light and configured ambient illumination | `BuildEnvironment()` |

No Asset Store packs, downloaded car models, road textures, stock photographs,
external font files, music or sound-effect files are included. Glass is represented
with an opaque dark material. The lamps are decorative geometry. Cars use simplified
physics, with visual front-wheel steering and no suspension simulation.

You can inspect how every visible object is created in
`Assets/ParkAndGo/Scripts/ParkingGame.cs`. The scene preview is generated using that
same code, and each level is reconstructed when played.

## Unity documentation used as implementation references

- Primitive objects and their built-in meshes
  https://docs.unity.com/en-us/engine/6000.0/manual/working-with-gameobjects/gameobject-fundamentals/primitive-objects
- Creating primitive GameObjects through code
  https://docs.unity3d.com/ja/current/ScriptReference/GameObject.CreatePrimitive.html
- Rigidbody physics API
  https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/rigidbody
- Keyboard input API
  https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/input/getkey

These links document engine features. The project layouts and assembled car and
environment designs were created for this delivery.
