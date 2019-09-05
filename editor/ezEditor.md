![ezEditor](editor/ezEditor.jpg)


## Compiling

The editor currently only builds on Windows and requires Qt. See How to set up Qt for details.

## Setting Up a Custom Project

When you create a custom project, you must make a few configurations.

Select Editor > Create Project and select an empty folder where your project should end up.

Now select Editor > Project Settings > Data Directories. Click the button to add another folder. By default Trunk/Data/Base should already be included, because this folder contains all crucial shaders and materials for scene editing. You may want to add additional folders, such as the FreeContent folder.

After closing and reopening the project you are now good to go to create your first scene: Editor > Create Document > MyFirst.ezScene

## Importing Assets

ezEngine represents assets with a dedicated document on the editor side. Typically to get e.g. a texture into the engine, you need to go to Editor > Create Document and choose Texture Asset. Then fill out the document properties to point to your source asset (e.g. a DDS or TGA file).

For common asset types (e.g. meshes and textures) you can automate parts of the process by selecting Editor > Import Assets and then browse for one or multiple source asset files. The following steps will automatically execute the basic steps, which saves a lot of time. 

## See Also

* [Tools](Tools)
