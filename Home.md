# Aseprite Shader View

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