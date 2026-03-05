Shaders use the GLSL language. Most of their inner workings are hidden from the user and only a part resembling ShaderToys setup has to be written. Shaders are dynamicly compiled and will cause a popup dialog within Aseprite to appear when encountering an error (line numbers should give a hint on what caused the error).
<br><br>

## Template
```GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord) {  
   fragColor = texture(iChannel0, fragCoord / iResolution.xy);
}
```
<br>

## 3D functionality
When dealing with loaded OBJ files it becomes necessary to introduce perspective.<br>
When starting the first line of the shader with a "#define USE3D" the view will switch into a orthographic orbiting camera.<br>
Inputs are now raycasted onto the mesh surface and shader inputs provide a few more options to deal with the 3D camera.
<br><br>

## Inputs
Most inputs should be familiar to regulars of ShaderToy.com.
Some input values (like delta time) make little sense in this context but are included for completeness to make it easier to port shaders.
Buffer related inputs are not included since the view only supports single pass shaders.
Additionally to the familiar inputs the view provides a few matrices and vertex information to work with 3D meshes.

| name               | type    | usage                                               |
|--------------------|:-------:|-----------------------------------------------------|
| **# Common**       |         |                                                     |
| iResolution        | vec3    | Size (XY) and Aspect (Z) of the main texture        |
| iTime              | float   | Time passed since view started                      |
| iTimeDelta         | float   | Time passed since last frame                        |
| iFrame             | float   | Animation frame of main texture (from Aseprite)     |
| iFrameRate         | float   | 1.0f / deltaTime                                    |
| iChannelTime       | float[] | Currently same as iTime                             |
| iChannelResolution | vec3[]  | Same as iResolution but for each texture            |
| iMouse             | vec4    | Position (XY) Left (Z) Right (W) click of the mouse |
| **# Textures**     |         |                                                     |
| iChannel0          | sampler | Main texture (the sprite) sent from Aseprite        |
| iChannel1          | sampler | Additional uploadable texture channel               |
| iChannel2          | sampler | Additional uploadable texture channel               |
| iChannel3          | sampler | Additional uploadable texture channel               |
| **# Matrices**     |         |                                                     |
| uView              | mat4    | View matrix                                         |
| uInverseView       | mat4    | Inverted view matrix                                |
| uProjection        | mat4    | Projection matrix (orthographic)                    |
| uInverseProjection | mat4    | Inverted projection matrix (orthographic)           |
| **# Geometry**     |         |                                                     |
| iPosition          | vec3    | XYZ in world space                                  |
| iNormal            | vec3    | Normal direction in world space                     |
| iTexcoord          | vec2    | 0-1 uv coordinates (for pixels use fragCoord)       |
| iMeshID            | float   | Mesh ID when uploading multiple submeshes           |