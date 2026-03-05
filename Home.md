# Getting started
This extension is mainly focused on user created content.<br>
While there are a few examples included by default it's main power lies within the loading of custom shaders so a basic understanding of the GLSL language is a must have.
To get a better understanding of how to set up your own try take a look inside the .glsl and .lua files within the user content folder.
To supplement this a basic user API and writing guide is also provided within this wiki.
<br><br>

## Navigating the extension
<img width="331" height="295" alt="image" src="https://github.com/user-attachments/assets/88f213d7-d7fe-4904-b8ca-a69cdb2fd228" />
<br>
When running the extension via File>ShaderView the user will open both the Shader View as well as a dialog to control it.<br>
Input for dialog and the view are as follows:<br>
<br>

**Options**

* Shader: Dropdown to select a glsl file. Files are parsed from the user content folder (by default /shaders) within the extensions main directory
* OpenFolder: Opens the user content directory within the native file explorer
* Refresh: Rescans the user content folder for new .glsl files and reloads the currently loaded shader

**Export**

* Range: Allows the user to export all frames within the opened sprite
* Scale: Upscale value of the sprites width and height when exporting
* Export: Renders the current shader within the view into an image and opens it as a new sprite within Aseprite

**View**

* Left / Right mouse: Raycast surface and send pixel coordinates and button to the shader and companion scripts
* Middle mouse click: (2D) Drag view (3D) Orbit camera
* Middle mouse scroll: Zoom in and out

<br>

# Extension folder structure
```
shaderView
├ ShaderView.lua          plugin client code
├ platform-x64/86         contains platform specific builds
├ package.json            extension creator settings
├ log.txt                 output log generated when running the view
│
└ shaders                 _ folder for user content _
  ├ Filename.glsl         shader file / will be shown in the dialog
  ├ Filename.lua          companion script (needs same name as .glsl file
  ├ Image.png             image files required by companion scripts
  └ Mesh.obj              object files required by companion scripts
```

<br>

# Plugin config
Found at the start of the ShaderView.lua file.
In most cases the user has little reason to touch this but there are a few options available.

| Option              | Description                                            | Default    |
|:--------------------|:-------------------------------------------------------|:-----------|
| portConfig          | Localhost port used by the view                        | "9000"     |
| fileDirectoryConfig | Directory to find user content                         | "shaders"  |
| logFileConfig       | Relative path to the generated log file                | "Log.txt"  |
| debugConfig         | Alternative path for Shader View process for debugging | false      |
| exportLimitConfig   | Max amount of loops export can do before stopping      | 128        |

<br>

# FAQ
### Do I have to set up .lua companion scripts for all my shaders?
No. If you just want to preview something simple the GLSL shaders will be able to run completly self contained. These scripts provide additional hooks in case the basic preview and exporting functionality are not enough.

### Can you provide an implementation for platform XYZ?
The c# project is cross platform and can publish to any Desktop platform. I only own a Windows system so I am not able to test any of the other platforms.
If your platform is neither a windows x86 or a x64 osx / linux / windows you will also have to add a few lines within the ShaderView.lua script.

### Aseprite gives me warnings when I try to run the extension?
Aseprite is very careful when it comes to handling any external files. The source code is completely visible and easy to build so that is definitely an option if you don't trust the premade build.

### I only see a black quad when I load the view?
This can happen in two cases: You don't have any sprite open inside Aseprite or the client was disconnected. You can find the connection log within the Log.txt file in the extension folder.

### I encountered an error and the view is trapped in a loop of failed websocket messages?
I tried to find all scenarios where this can happen and at worst made the plugin shut itself down. If you still encounter something like that only a restart of Aseprite will work. Please create an issue on github in this case.

### Can I remove the example shaders?
Sure just delete everything inside the user content folder. Just leave "Default.glsl" alive to have an entry point. Sharing shaders is also as easy as copying them into that directory.