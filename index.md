**tl Math Wiki.**

### 1-What is tl Math?

### 2-What is GLSL?

### 3- How to quick load a preset without coding ?

### 4- Quick overview of the menus

### 5- Expression vs full Shader

### 6- Example step by step in expression rgb mode

### 7- Example step by step in expression split mode

### 8- Example step by step in glsl mode



***

**1- What is tlMath?**
 
tlMath is an After Effect Hybrid add-on for After Effect. That means there is a plug-in side and a panel side.
The plug-in interpret GLSL shaders, convert them to Effects, with customizable parameters. The panel side is the interface to write the shader, customize parameters, access to the library, give a name and tags to the preset, import or export it.

***

**2- What is GLSL?**

GLSL is a high level language made by the kronos group. It's written for graphic cards and is rendered in an opengl context. Video games use it since 2004 and opengl2, in 3d programs  but some vfx production tools also use it, like Autodesk Flame. A web and mobile version has been created: openglES. Some example on the web are based on this version but the plugin ***uses the glsl 330 version.***. (wich goes with openg 3.3) Don't worry most of openglES shaders work in 330.
On the hardware requirement, opengl 3.3 was realized ten years ago, so if you can use After Effect 2017 or higher the plugin may works. Each shaders installed  in the library works on an intel graphic card so don"t worry on this side.

The wiki will teach you the basic of this language but you should have a look to some nice websites to learn it.

* [the book of shaders](https://thebookofshaders.com) In my opinion it's one of the best to enter in GLSL's world.

* [shadertoy](www.shadertoy.com). It's the best library of shader. There are all type of shaders, from basic to complex. One of the creator team, Inigo Quilez has made a nice video tutorial for beginner https://www.youtube.com/watch?v=0ifChJ0nJfM.

 * [glsl-Sandbox](http://glslsandbox.com/) It's also a library but without search engine. So you can navigate explore

 *[logik matchbook](https://logik-matchbook.org/). This website has a lot of glsl shaders written for autodesk Flame, but it's easy to adapt in the plugin. 

**3- How to  load  quickly a preset without coding ?**

**4- Quick overview of the Menus**

**5- Expression vs full Shader**

**6- Example step by step in expression rgb mode**

**7- Example step by step in expression split mode**

**8- Example step by step in glsl mode**

**9- Preset structure in the json file**