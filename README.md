# Obstacle Course

A 3D obstacle-course game made in **Unity 2022.3.15f1**. Guide your player through the course while dodging spinners, falling droppers and moving obstacles — every bump counts against you.

## How to play

- **WASD / arrow keys** — move the player
- Avoid the obstacles: anything you hit turns red
- The number of hits is shown in the Unity console

## Scripts

| Script | What it does |
|--------|--------------|
| `Assets/Scripts/Mover.cs` | Player movement |
| `Assets/Scripts/Scorer.cs` | Counts how many times you hit something |
| `Assets/Scripts/ObjectHit.cs` | Turns obstacles red when hit |
| `Assets/Scripts/Spinner.cs` | Rotating obstacles |
| `Assets/Scripts/Dropper.cs` | Objects that appear and drop after a delay |

## Getting started

1. Install **Unity 2022.3.15f1** via Unity Hub.
2. Clone this repository and add the folder in Unity Hub (**Add → Add project from disk**).
3. Open `Assets/Scenes/SampleScene.unity` and press Play.
