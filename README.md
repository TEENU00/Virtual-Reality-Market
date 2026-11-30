# Virtual Reality Market

A first-person 3D supermarket simulation built in Unity. The player walks through a virtual store, looks at a product to bring up its details, and adds/removes items from a running shopping cart with a live running total.

> Note: this currently runs as a desktop first-person experience (keyboard/mouse), not a headset-tracked VR app. See "VR headset support" below if you want to take it there.

## Features
- First-person movement and look (WASD + mouse)
- Raycast-based product interaction — look at a product and press `E` to view its details
- Live shopping cart with running total, add/remove items (`CartManager`, `ProductUI`)
- Product data defined per-object (`ProductData`) — name, price, stock

## Built with
- Unity, C#
- Unity Starter Assets (first-person controller)
- TextMesh Pro (UI text)

## Getting Started

### Prerequisites
- Unity Hub + Unity Editor (match the version in `ProjectSettings/ProjectVersion.txt`)

### Running the project
1. Clone the repository:
   ```bash
   git clone https://github.com/TEENU00/Virtual-Reality-Market.git
   ```
2. Open the project folder in Unity Hub.
3. Open the main scene under `Assets/`.
4. Press Play. Walk with WASD, look with the mouse, press `E` on a product to view it.

## VR headset support
The project name is aspirational right now — it's a desktop first-person simulation. To make it an actual headset VR app, swap the Starter Assets first-person controller for Unity's **XR Interaction Toolkit**, replace the `E`-key raycast in `ProductInteraction.cs` with a VR controller ray/grab interactor, and add an XR Rig to the scene.

## License
MIT License — see [LICENSE](LICENSE).
