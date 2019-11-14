

## MeshEditor

The main-gui class is [MeshEditor](https://github.com/Luecx/FEA_Solids/blob/master/src/solids_2d/visual/application/MeshEditor.java)

### Known bugs
 * selecting a node with the mouse will highlight the node in the underformed state
 * trying to repaint the panel when it is solving the problem can cause the solver to crash
 * the key and label for displaying the E-module and the displacement is swapped

### Important notes
 * ! It is very important to not update the screen while it is solving the problem. This might cause crashes! This is only ensured during topology optimization!
 * a cartesian coordinate system is used. `x` goes to the 'right' and `y` goes to the 'top'.
 * the display has always the same `x` and `y`-range which can be adjusted under.
 

------

### Creating meshes
Mesh > new Mesh (`ctrl + N`) offers 2 templates to choose from including a sketch:
 1. rectangle form defined by `width` and `height`.\
 `subdivisions x` defines the amount of subdivisons in `x`-direction.\
 `subdivisions y` defines the amount of subdivisons in `y`-direction.
   
 2. rectangle form defined by `R1`,`R2`,`L`,`phi`. \
    `R1` is the inner radius.\
    `R2` is the outer radius.\
    `L` is the length of the non curved part at both ends of the arc.\
    `phi` is the angle at which the arc is curved.\
    `subdivisions x` defines the amount of subdivisons in `x`-direction.\
    `subdivisions y` defines the amount of subdivisons in `y`-direction.
  
------  
### Camera controls
`Visual` offers 6 camera controls:
* move up (`arrow up`)
* move down (`arrow down`)
* move left (`arrow left`)
* move right (`arrow right`)
* zoom in (`numpad+`)
* zoom out (`numpad-`)

------
### Render controls
`Visual` offers the following render controls:
   * render wireframe (`w`) to render a border around each triangle
   * render grid (`g`) to render a grid in the background
   * render loads (`b`) to render the boundary conditions
   * render keybinds (`k`) to render all the keybinds in the bottom left corner
   * render mohr (`m`) to render the direction of the force

Furthermore, it offers different render-modes:
   * render nothing (`0`)
   * render stress (`1`) to render von-mises stress
   * render displacement (`2`) to render the displacement
   * render render E-Module (`3`) to render youngs-module
   * render stress x (`4`) to render the stress in `x-direction` aka. `sigma_x`
   * render stress y (`5`) to render the stress in `y-direction` aka. `sigma_y`
   * render stress xy (`6`) to render the stress in `xy-direction` aka. `tau`
   * render displacement x (`7`) to render the displacement in `x-direction`
   * render displacement y (`8`) to render the displacement in `y-direction`
   
The color-palette can be adjusted by tweaking the upper and lower limit: 
   * increase upper limit (`U`) to scale the upper limit by 1/0.6
   * decrease upper limit (`Z`) to scale the upper limit by 0.6
   * increase lower limit (`T`) to scale the lower limit by 1/0.6
   * decrease lower limit (`R`) to scale the lower limit by 0.6
This will reset when the render mode is changed.

------

### Generating boundary conditions
To generate boundary conditions, there are 2 panels on the left hand side of the window (`selective generation`, `automatic generation`). both can generate either a support or a force. the difference is that automatic generation takes a range of x` and `y`-values. Any node that satisfies these conditions will receive the given boundary. whereas when using the selective generation, the user is required to click on a node in the frame. It is helpful to activate wireframe for this. The selected node will be highlighted in red.

------

### Solving
To solve the given mesh including the boundary conditions, click on `Solver > solve`
This will deactivate wireframe and activate the stress rendering.

### Topology optimization
There is one method of optimization implemented so far (`Solver > topology optimization > Simple`) which iteratively optimizes the structure without using gradients.
1. evaluate maximum young-module in structure
2. initialize `cutoff_ratio = cutoff_ratio_start`
3. 
   loop until cutoff_ratio >= cutoff_ratio_end
   1. calculate stresses
   2. if maximum stress exceeds `max_stress` </mul> `max_stress_interrupt`, the algorithm is finished\
   3. iterate over `cutoff_ratio` elements with the lowest stress and if `element_stress < max_stress * cutoff_limit`, 
reduce youngs-module by a factor of `cutoff_ratio_strength`
4. increase `cutoff_ratio` by `cutoff_step`
------
### Galery

![](https://image.prntscr.com/image/1TgsUl6jTWyXefpJSgqI1Q.png)
* rectangle (500 x 100)
* default settings
* time: 1h


![](https://image.prntscr.com/image/JoVFFTixQu_1eB_eGcRtVg.png)
* rectangle (100 x 100)
* default settings
* time: a few minutes






