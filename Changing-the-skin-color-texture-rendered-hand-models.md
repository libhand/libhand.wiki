(This page originally the answer to a GitHub issue. As of Nov 2019, LibHand does NOT include any alternative skin color textures. If anybody produces some, they will be included as part of LibHand. LibHand needs a comprehensive set of hand textures (as well has hand poses) to save everyone recreating them.)

The texture is located at `hand_model/blender/hand_texture.png`:

![hand_texture](https://cloud.githubusercontent.com/assets/1414379/22728980/85c372d8-ee30-11e6-9883-322aa7ad4d86.png)

The reason the texture is warped is due to UV mapping. Modifying this file allows would allow you to change the skin color of the hand in any way you like. It it's certainly should be enough to apply a simple skin color change. It's possible to do something like this: (youtube video)

[![How to Change a Person's Skin Color from Dark to Light in Photoshop](https://img.youtube.com/vi/pO7gq_2BvZw/0.jpg)](https://www.youtube.com/watch?v=pO7gq_2BvZw).

I'm sure you can find some tutorials on the web for Gimp or your preferred image manipulation tool. 

For more complex changes that require changes to specific parts of the hand, the UV mapping makes it almost impossible. To modify in 3D, you need to use a program like Blender to paint the texture in 3D. (Warning: Blender has a large learning curve if you don't have 3D modelling experience). Here's a tutorial I have used in the past when I needed to modify the LibHand model: (youtube video)

[![Unwrapping and Texturing in Blender 3d (Clone Painting)](https://img.youtube.com/vi/p4ngVoGIj1Q/0.jpg)](https://www.youtube.com/watch?v=p4ngVoGIj1Q)