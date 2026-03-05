# Aseprite Shader View

## Navigating the extension
<img width="331" height="295" alt="image" src="https://github.com/user-attachments/assets/88f213d7-d7fe-4904-b8ca-a69cdb2fd228" />
<br>
When running the extension via File>ShaderView the user will open both the Shader View as well as a dialog to control it.<br>
The dialogue is split into two sections:<br>
<br>

**Options**

* Shader: Dropdown to select a glsl file. Files are parsed from the user content folder (by default /shaders) within the extensions main directory
* OpenFolder: Opens the user content directory within the native file explorer
* Refresh: Rescans the user content folder for new .glsl files and reloads the currently loaded shader

**Export**

* Range: Allows the user to export all frames within the opened sprite
* Scale: Upscale value of the sprites width and height when exporting
* Export: Renders the current shader within the view into an image and opens it as a new sprite within Aseprite

<br>

## Extension folder structure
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
  └ Mesh.obj              object files required by copanion scripts
```

<br>

## Plugin config
Found at the start of the ShaderView.lua file.
In most cases the user has little reason to touch this but there are a few options available.

| Option              | Description                                            | Default    |
|:--------------------|:-------------------------------------------------------|:-----------|
| portConfig          | Localhost port used by the view                        | "9000"     |
| fileDirectoryConfig | Directory to find user content                         | "shaders"  |
| logFileConfig       | Relative path to the generated log file                | "Log.txt"  |
| debugConfig         | Alternative path for Shader View process for debugging | false      |
| exportLimitConfig   | Max amount of loops export can do before stopping      | 128        |