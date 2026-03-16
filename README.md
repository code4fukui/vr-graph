# vr-graph
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

JavaScript library for creating 3D graphs in the browser using A-Frame.

## Demo
[Demo page](https://code4fukui.github.io/vr-graph/)

## Features
- Generates 3D graphs from mathematical functions
- Customizable origin position, scale, and z-scale
- Supports two sample functions: `z = Math.pow(x, 2) * Math.sin(y)` and `z = Math.sin(x) * Math.sin(y)`

## Usage
1. Include the required files:
   ```html
   <script type="module" src="https://js.sabae.cc/aframe.js"></script>
   <script type="module" src="showGraph.js"></script>
   ```
2. Call the `showGraph` function with your desired parameters:
   ```javascript
   const f = (x, y) => {
     return Math.sin(x) * Math.sin(y);
   };

   const orgpos = { x: 0, y: 1.5, z: -1.2 };
   const scale = 5;
   const zscale = 0.3;
   showGraph(f, orgpos, scale, zscale);
   ```

## License
This project is licensed under the [MIT License](LICENSE).
