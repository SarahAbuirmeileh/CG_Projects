
# Computer Graphics Projects💡

We have two main projects

## 1. Elementary CG Algorithms
### Overview
Welcome to the Table Lamp project, developed at Palestine Polytechnic University. This project provides a versatile rendering widget implemented in C++ using the Qt framework and is built using CMake. The widget is designed to facilitate the drawing of various geometric shapes, including lines, circles, ellipses, and arcs. Using these basic shapes I used them to draw a simple Lamp.

Whether you're a student exploring computer graphics or a developer seeking a lightweight graphics rendering tool, RenderWidget aims to meet your needs and goals. 🎯🔥

<br><br>

### Features 💻
1. Drawing Lines 📈 <br>
The Render Widget supports two efficient functions for drawing lines - the Bresenham algorithm (draw Line) implementing in two ways , providing flexibility in line rendering.

2. Drawing Circles ⚪️<br>
Efficiently draw circles using the incremental method.

3. Drawing Arcs 🌈<br>
Specify the center, start angle, end angle, and radius to draw precise arcs using the drawArc method.
 
4. Drawing Ellipses 🥚<br>
Create ellipses by specifying the center and major and minor axes with the drawEllipse method.

5. Clipping Lines 📏<br>
   Added functionality for clipping lines using the Cohen-Sutherland algorithm
   
6. Filling Convex Polygons  🎨🖌<br>
Filling convex and H-convex polygons using scanline filling technique.


<br><br>

### Drawing a Table Lamp 💡🛋️
The following picture show the table lamp that we draw using the simple functionality provided above.

<img src="https://github.com/SarahAbuirmeileh/SarahAbuirmeileh/assets/127017088/7da39e92-afcf-4da3-a87e-d39789a68c8f" width="550" height="550">


<br><br>

### Drawing a Car 🚗✨
The following picture show the car that we draw using the simple functionality provided above.

<img src="https://github.com/SarahAbuirmeileh/SarahAbuirmeileh/assets/127017088/40b5448a-5dea-4e94-a95e-ff7a7b838f61" width="550" height="550">


<br><br>

### Note 📝
Dimensions of the level in which the drawing is made are like this: 

<img src="https://github.com/SarahAbuirmeileh/SarahAbuirmeileh/assets/127017088/6f8a4838-76ec-4501-b011-146ef2787188" width="550" height="550">

<br> 

But if you want to use this dimension ⬇️ you can call the functinn mapPoint(x,y) to map it to the original dimension

<img src="https://github.com/SarahAbuirmeileh/SarahAbuirmeileh/assets/127017088/e0e124c1-fd53-4450-a904-a0bc15906a5b" width="550" height="550">

---

## 2. 3D Interaction Techniques

### Overview 🎯
The OpenGL 3D Interaction Module is a custom component designed for rendering and interacting with 3D graphics using OpenGL. It offers functionalities for zooming, rotating and mouse interaction. As shown here:

![image](https://github.com/SarahAbuirmeileh/SarahAbuirmeileh/assets/127017088/dc5a2885-e252-41b3-84f3-f225744de0b1) <br>


### Usage 👩🏻‍💻
To integrate the OpenGL 3D Interaction Module into your project, include the header file OpenGLInteraction.h. Then, instantiate an object of the module within your user interface. You can interact with the module by invoking its functions and handling mouse events.

### Dependencies 📌
* Qt Framework: This module relies on the Qt framework, specifically utilizing QOpenGLWidget for OpenGL rendering and event handling.
* OpenGL (GLUT): OpenGL is used for rendering 3D graphics, and some functionalities require the OpenGL Utility Toolkit (GLUT).


### Features 💻
1. Zooming: Supports zooming in and out of the scene using the zoomIn() and zoomOut() functions in two different ways (POV & FOV).
2. Rotation: Allows rotation around the X, Y, and Z axes through specific rotation functions like rotateAboutX() and rotateAboutY(), using mouse and buttons.
3. Mouse Interaction: Responds to mouse events such as press, release, and movement, enabling interactive manipulation of the view.


### Functionality  ⚙️✨
* Initialization: Initializes OpenGL settings in the initializeGL() function, configuring the viewport and projection matrix.
* Rendering: Graphics are rendered in the paintGL() function, where OpenGL commands draw the cube.
Event Handling: Mouse events (press, release, move) are handled in the corresponding event functions (mousePressEvent(), mouseReleaseEvent(), mouseMoveEvent()).
* Cube Drawing: Draws a cube using OpenGL commands within the drawCube() function, specifying vertex coordinates and colors.
