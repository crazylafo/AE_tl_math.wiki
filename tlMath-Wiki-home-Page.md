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
`var1`|TYPE | DESCRIPTION|
`var2`|TYPE | DESCRIPTION|
`var3`|TYPE | DESCRIPTION|
`var4`|TYPE | DESCRIPTION|
`pt1_x`|TYPE | DESCRIPTION|
`pt1_y`|TYPE | DESCRIPTION|
`pt2_x`|TYPE | DESCRIPTION|
`pt2_y`|TYPE | DESCRIPTION|
`cl1_red`|TYPE | DESCRIPTION|
`cl1_green`|TYPE | DESCRIPTION|
`cl1_blue`|TYPE | DESCRIPTION|
`cl2_red`|TYPE | DESCRIPTION|
`cl2_green`|TYPE | DESCRIPTION|
`cl2_blue`|TYPE | DESCRIPTION|

5.4 Layer Properties
Access the transform properties of the current layer from the math expressions
layerWidth"
"layerHeight"
"layerTime_sec";
"layerDuration"
"layerPosition_x"
"layerPosition_y"
"layerPosition_z"
"layerScale_z"
"layerScale_y"
"layerScale_z"

5.5
"compWidth"
"compHeight"
"compFps"


7- FUNCTIONS

8- MORE EXEMPLES
