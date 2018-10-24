Welcome to the AE_tl_math wiki!

Discover the plugin, write expression to the pixel level.

1-THE UI

2- BASIC EXEMPLE

4-THE GRAMMAR

**5-THE VARIABLES**

5.1 Pixel Access

NAME| TYPE | DESCRIPTION|
---------|--------|--------|
`xL`       | float  | Coordonate of the current pixel on the x axis|
`yL`       | float  | Coordonate of the current pixel on the y axis|
`inP_red`  | float  | value of red channel from the current pixel|
`inP_green`| float  | value of green channel from the current pixel|
`inP_blue` | float  |  value of blue channel from the current pixel|
`inP_alpha`| float  |  value of alpha channel from the current pixel|
`inP_luma` | float  | value of luma  from the current pixel|

5.2 Matrix 3*3of pixels around
You can access to the pixels around with the Vec3_channel[mat] function where mat is an integer between 0 and 8.
In the layout, the number 4 represents the current pixel, the other number represents the index of each pixel arounds  
   
 0 | 1 | 2 |
---|---|---|
 3 | **4** | 5 |
 6 | 7 | 8 |

MATRIX NAME| TYPE INPUT | TYPE OUPUT| DESCRIPTION|
---------|--------|--------|--------|
`vec3_red[mat]`  | int   | float  | Access to the red channel from pixel around. mat is an integer between 0 and 8
`vec3_green[mat]`  | int   | float  | Access to the green channel from pixel around. mat is an integer between 0 and 8
`vec3_blue[mat]`  | int   | float  | Access to the blue channel from pixel around. mat is an integer between 0 and 8
`vec3_alpha[mat]`  | int   | float  | Access to the alpha channel from pixel around. mat is an integer between 0 and 8

5.3 Effect UI parameters
The plugin has some classical paramaters to comunicate with the other After Effects parameters, other effects ect. The next table describe the access to the value with the math Parser.

NAME| TYPE | DESCRIPTION|
---------|--------|--------|
`var1`| float | Value of the slider variable 1 |
`var2`| float | Value of the slider variable 2 |
`var3`| float | Value of the slider variable 3 |
`var4`| float | Value of the slider variable 4|
`pt1_x`| float | X value of Point one |
`pt1_y`| float | Y value of Point one |
`pt2_x`| float | X value of Point Two |
`pt2_y`| float  | Y value of Point Two  |
`cl1_red`| float | red value of parameter Color One |
`cl1_green`| float  | green value of parameter Color One |
`cl1_blue`| float  | blue value of parameter Color One |
`cl2_red`| float  | red value of parameter Color Two |
`cl2_green`| float | green value of parameter Color Two |
`cl2_blue`| float | blue value of parameter Color Two |

5.4 Layer Properties

Access to the transform properties of the current layer from the math expressions

NAME| TYPE | DESCRIPTION|
---------|--------|--------|
`layerWidth` |
`layerHeight` |
`layerTime_sec` |
`layerDuration` |
`layerPosition_x` |
`layerPosition_y` |
`layerPosition_z` |
`layerScale_z` |
`layerScale_y` |
`layerScale_z` |

5.5

Access to the compositions properties

NAME| TYPE | DESCRIPTION|
---------|--------|--------|
`compWidth`| float | 
`compHeight` | float |
`compFps` | float |


7- FUNCTIONS

8- MORE EXEMPLES
