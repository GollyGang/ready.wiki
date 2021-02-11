`File > Export Mesh...` and `File > Start Recording...` now support saving meshes as .PLY format, with vertex colors. Or you can use OBJ, which doesn't support vertex colors.

When importing a .ply file into Blender 2.8, use this option to show the vertex colors:

![image](https://user-images.githubusercontent.com/647092/107132740-809e9300-68d9-11eb-8e84-6eff472236d9.png)

For animating meshes, the [Stop-motion-OBJ](https://github.com/neverhood311/Stop-motion-OBJ) add-on for Blender supports OBJ and PLY files. Use the same option as above to show the vertex colors in the viewport:

![bunny_blender](https://user-images.githubusercontent.com/647092/107132761-b2175e80-68d9-11eb-8c7a-c0f859022367.gif)

To see the vertex colors when _rendering_, make a new material and click here to set the material base color:

![image](https://user-images.githubusercontent.com/647092/107133097-ba24cd80-68dc-11eb-9476-7f20cf5b40e2.png)

and then here to choose vertex colors:

![image](https://user-images.githubusercontent.com/647092/107133116-dd4f7d00-68dc-11eb-97d5-caa5c1e4131a.png)

Result:

![bunny_blender_rendered](https://user-images.githubusercontent.com/647092/107133352-286a8f80-68df-11eb-996f-bdea5a9e13a1.gif)

(This was with the Eevee renderer. Can we do the same thing with Cycles?)