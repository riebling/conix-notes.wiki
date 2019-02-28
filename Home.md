# er1k's notes on CONIX projects - in reverse chronological order
concepts appear in Upper Case and may appear in the Terminology Appendix at the end

## Notes 
* TOOL requirement: Visual Studio 2015 with Update 3+ installed, and be sure you’ve checked off “Tools and Windows 10 SDK” during the install. You can go back and run the Visual Studio installer again to select these options, of course—just run the Update 3 (or higher if applicable) installer again

* HoloToolkit-Unity: https://github.com/Microsoft/HoloToolkit-Unity.git 
* Unity for AR has a "World Anchor" menu item. Supports multiple anchors. Coded in C#
* Scanning a room using Unity AR creates a "Room Model" variable mesh
* Unity supports uploading projects to the cloud for collaboration. Maybe we can utilize this feature to synchronize World Model* updates

* If there is only 1 camera to look at the world, it can take 2 pictures to get a 'stereo' view of the world. Would it take 3 pictures to get a more 3D view? ARENA uses numerous cameras!

* Code goes with you
  - like cellphone does?
  - like your home folder across multiple machines?

* Unity objects have scripts
   - what language?
   - how could we do this for world scene items, eg chairs: "sittable" "animation sit"

## Terminology Appendix

 * World Model - meshes of objects gleaned from the Real World by various techniques, such as scanning with depth cameras

 * ARENA - CONIX lab space used to experiment with mixed reality

 * Mixed Reality - I like this term better than Augmented Reality because it's easier to pronounce. But fear that "AR" will be stuck with us, even easier.