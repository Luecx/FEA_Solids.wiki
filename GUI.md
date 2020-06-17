

## MeshEditor





The main-GUI class is [MeshEditor](https://github.com/Luecx/FEA_Solids/blob/master/src/solids_2d/visual/application/MeshEditor.java).



### Important notes
 * It is very important to not update the screen while it is solving the problem. This might cause crashes! This is only ensured during topology optimization!
 * A cartesian coordinate system is used. `x` goes to the 'right' and `y` goes to the 'top'.

 

------

### Creating meshes
Mesh > new Mesh (`ctrl + N`) offers 2 templates to choose from including a sketch:
 1. Rectangle form defined by `width` and `height`.\
 `Subdivisions x` defines the amount of subdivisons in `x`-direction.\
 `subdivisions y` defines the amount of subdivisons in `y`-direction.
   
 2. Arc form defined by `R1`,`R2`,`L`,`phi`. \
    `R1` is the inner radius.\
    `R2` is the outer radius.\
    `L` is the length of the non curved part at both ends of the arc.\
    `Phi` is the angle at which the arc is curved.\
    `Subdivisions x` defines the amount of subdivisons along the curve.\
    `Subdivisions y` defines the amount of subdivisons perpendicular to the curve.

 3. Square with hole defined by `A`,`R`. \
    `R` is the inner radius.\
    `A` is the side length of the square.\
    `Subdivisions x` defines the amount of subdivisons along one side of the square.\
    `Subdivisions y` defines the amount of subdivisons in from the center to the border of the square.
  
------  
### Camera controls
`Visual` offers 6 camera controls:
* Move up (`ctrl + arrow up`).
* Move down (`ctrl + arrow down`).
* Move left (`ctrl + arrow left`).
* Move right (`ctrl + arrow right`).
* Zoom in (`ctrl + numpad+`).
* Zoom out (`ctrl + numpad-`).

------
### Render controls
`Visual` offers the following render controls:
   * Render wireframe (`ctrl + w`) to render a border around each triangle.
   * Render grid (`ctrl + g`) to render a grid in the background.
   * Render loads (`ctrl + b`) to render the boundary conditions.
   * Render keybinds (`ctrl + k`) to render all the keybinds in the bottom left corner.
   * Render mohr (`ctrl + m`) to render the direction of the force.

Furthermore, it offers different render-modes:
   * Render nothing (`ctrl + 0`).
   * Render stress (`ctrl + 1`) to render von-mises stress.
   * Render displacement (`ctrl + 2`) to render the displacement.
   * Render render E-Module (`ctrl + 3`) to render youngs-module.
   * Render stress x (`ctrl + 4`) to render the stress in `x-direction` aka. `sigma_x`.
   * Render stress y (`ctrl + 5`) to render the stress in `y-direction` aka. `sigma_y`.
   * Render stress xy (`ctrl + 6`) to render the stress in `xy-direction` aka. `tau`.
   * Render displacement x (`ctrl + 7`) to render the displacement in `x-direction`.
   * Render displacement y (`ctrl + 8`) to render the displacement in `y-direction`.
   
The color-palette can be adjusted by tweaking the upper and lower limit: 
   * Increase upper limit (`ctrl + U`) to scale the upper limit by 1/0.6.
   * Decrease upper limit (`ctrl + Z`) to scale the upper limit by 0.6.
   * Increase lower limit (`ctrl + T`) to scale the lower limit by 1/0.6.
   * Decrease lower limit (`ctrl + R`) to scale the lower limit by 0.6.
This will reset when the render mode is changed.

------

### Generating boundary conditions
To generate boundary conditions, there are 2 panels on the left hand side of the window (`selective generation`, `automatic generation`). Both can generate either a support or a force. The difference is that automatic generation takes a range of `x` and `y`-values. Any node that satisfies these conditions will receive the given boundary. Whereas when using the selective generation, the user is required to click on a node in the frame. It is helpful to activate wireframe for this. The selected node will be highlighted in red.

------

### Changing material properties

There are some predefined materials under `Mesh > materials`. Custom materials can be added by one of two ways:
 1. Editing/adding the entries in `resources/material/default.txt` where the first entry is the name of the material, the second one is the elasiticity module and the third is the poisson-ratio.
 2. Creating a new file in `resources/material`. Any material defined in the file will be placed in a sub-menu.

Note that any material defined in `default` will **not** be placed in a sub-menu.

material properties can also be asigned using the `Mesh > material > new material` button.

------

### Solving
To solve the given mesh including the boundary conditions, click on `Solver > solve`.
After it has been solved, the stress will be displayed.

### Topology optimization
There is one method of optimization implemented so far (`Solver > topology optimization > Simple`) which iteratively optimizes the structure without using gradients.
1. Evaluate maximum young-module in structure.
2. Initialize `cutoff_ratio = cutoff_ratio_start`.
3. 
   Loop while `cutoff_ratio <= cutoff_ratio_end`.
   1. Calculate stresses.
   2. If maximum stress exceeds `max_stress` </mul> `max_stress_interrupt`, the algorithm is finished.
   3. Iterate over `cutoff_ratio` elements with the lowest stress and if `element_stress < max_stress * cutoff_limit`, 
reduce youngs-module by a factor of `cutoff_ratio_strength`.
   4. Increase `cutoff_ratio` by `cutoff_step`.


Debuging will create a new folder in the same directory as the .jar file called 'debugOutput'. Inside will be a new folder labeled by a timestamp. The timestamp equals the amount of seconds that passed since midnight, January 1, 1970 UTC.
Inside will be 2 images showing youngs-module and the stress after each iteration.


------

### Known bugs
 * trying to repaint the panel when it is solving the problem can cause the solver to crash.
 * reopening the window to run topology-optimization requries the Go-button to be pressed twice.
 
------

### Gallery

![](https://image.prntscr.com/image/1TgsUl6jTWyXefpJSgqI1Q.png)
* Rectangle (500 x 100).
* Default settings.
* Time: 10 min.


![](https://image.prntscr.com/image/JoVFFTixQu_1eB_eGcRtVg.png)
* Rectangle (100 x 100).
* Default settings.
* Time: a few minutes.


![](https://image.prntscr.com/image/P3_DhghQQ5ebiiwU4EoVkw.png)
* Arc with hole (connected, 40x30)
* Default settings
* Time: 1 minute






