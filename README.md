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

## Match both canvas resolutions to their displayed size

In [script.js](script.js), `arrowRenderer.setSize()` and the arrow camera aspect are set once during initialization. The main resize handler updates the main renderer, its projection matrices and wireframe material resolution only. If adapting the overlay for responsive sizes or moving the demo between displays with different device pixel ratios, include the arrow renderer and its camera in the resize path. Compare the axis overlay and pumpkin at the same camera angle before and after changing viewport width or browser zoom; inspect both backing canvas dimensions rather than changing geometry to compensate.
