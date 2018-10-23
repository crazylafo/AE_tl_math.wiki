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
var1
var2
var3
var4
pt1_x
pt1_y
pt2_x
pt2_y
cl1_red
cl1_green
cl1_blue
cl2_red
cl2_green
cl2_blue

5.4 Layer Properties
layerWidth",miP->layerWidthF);
                symbol_table.add_constant("layerHeight",miP->layerHeightF);
                symbol_table.add_constant("layerTime_sec",miP->layerTime_Sec);
                symbol_table.add_constant("layerTime_frame",miP->layerTime_Frame);
                symbol_table.add_constant("layerDuration",miP->layerDuration);
                symbol_table.add_constant("layerPosition_x", miP->layerPos_X);
                symbol_table.add_constant("layerPosition_y", miP->layerPos_Y);
                symbol_table.add_constant("layerPosition_z", miP->layerPos_Z);
                symbol_table.add_constant("layerScale_z", miP->layerScale_X);
                symbol_table.add_constant("layerScale_y", miP->layerScale_Y);
symbol_table.add_constant("layerScale_z", miP->layerScale_Z);

5.5
                symbol_table.add_constant("compWidth", miP->compWidthF);
                symbol_table.add_constant("compHeight", miP->compHeightF);
                symbol_table.add_constant("compFps", miP->compFpsF);


7- FUNCTIONS

8- MORE EXEMPLES
