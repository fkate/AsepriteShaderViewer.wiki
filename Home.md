# Aseprite Shader View

## Navigating the extension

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