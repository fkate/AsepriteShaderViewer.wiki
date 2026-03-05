Companion scripts are .lua files that share the same name as their .glsl counter part.
They are able to interface Aseprite with the Shader View via a few different entry points.
A companion script needs to create and return an Object with a set of given functions to recieve messages from the extension.
Lua objects can hold their own set of local variables (defined within {} and used via self.varName) that can be used to hold references over their lifetime.
<br><br>

## Template
```lua
ShaderScript = { }

function ShaderScript:setup(fileManager, client)
	
end

function ShaderScript:processInput(btn, x, y)
   return false
end

function ShaderScript:close()

end

return ShaderScript
```
<br>

## Setup function
The function is called once when the companion .glsl file is uploaded to the view.
This can happen both on selection via the dropdown or a refresh using the button.
It will receive the FileManager and Client to allow the user to interact with it's environment (refer to the respective API in the wiki).<br>
Use this function to set up additional Dialogs (refer to the Aseprite plugin API) or send data required by the shader via the Client.
<br><br>

## ProcessInput function
This function receives input any time the user clicks on a surface within the Shader View.<br>
**X** and **Y** hold the pixel coordinates within the Sprite. This means if the user is working with a Cel context it's potential offset has to be calculated into operations.
The **btn** value changed depending on the held button when clicking inside the view. A value of 1 indicated a pressed left click, a value of 2 a right click, a negative value is sent on the frame where the respective button was released (a zero value means no input happend).<br>
A return value of true can be given when a refresh of the view and the sprite becomes necessary after an operation (otherwise keep returning false).
<br><br>

## Close function
As the name suggests this will be called when the companion script gets unloaded. This can happen either on a shader switch or when the view closes for any reason.<br>
Use this function to clean up any resource or operation that was started by the script.