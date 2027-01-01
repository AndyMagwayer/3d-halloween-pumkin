# 3D Halloween Pumpkin
This project is a 3D modeling and animation project focused on creating a Halloween-themed pumpkin. The pumpkin is designed to be used in various applications such as games, animations, or virtual reality experiences. 

## Deploy: https://3d-halloween-pumkin-abdulaziz.netlify.app/


## Features
- Detailed 3D model of a Halloween pumpkin
- High-quality textures and materials
- Rigged and ready for animation
- Compatible with major 3D modeling software
- Suitable for various applications

## Getting Started
To get started with this project, follow the steps below:

### Prerequisites
- [3D Modeling Software](insert software requirement)
- [Rendering Software](insert software requirement)

### Installation
1. Clone this repository: `git clone https://github.com/AndyMagwayer/3d-halloween-pumkin.git`
2. Open the project using your preferred 3D modeling software.

## Usage
To use the Halloween pumpkin model in your project, follow these instructions:

1. Open your 3D modeling software.
2. Import the Halloween pumpkin model into your scene.
3. Customize the pumpkin's textures, materials, and animations to fit your project's requirements.
4. Render the scene with your preferred rendering software.
5. Integrate the rendered output into your desired application.

## Contributing
Contributions are welcome! If you have any ideas, suggestions, or improvements, please fork this repository and submit a pull request. 

## License
This project is licensed under the [insert license name]. See the [LICENSE](LICENSE) file for more details.

## Acknowledgments
- [Name of any individuals or resources you want to acknowledge]

Feel free to update and modify this template to fit your project's specific needs. Best of luck with your 3D Halloween Pumpkin project!

## Switch between camera projections without sharing unwanted input

[script.js](script.js) creates two OrbitControls instances, one for `persCamera` and one for `orthCamera`, both attached to `renderer.domElement`. `cameraChange()` selects which camera is rendered, but does not explicitly disable the inactive controls. If the projections should retain independent viewpoints, enable only the active controls when switching and test that rotating one projection does not alter the other.
