When writing companion scripts there a two objects provided for the user: One for local file management and one for client messages.

## FileManager

### FileManager.pluginPath
Holds the global path to the location of the extension.
<br><br>

### FileManager.filePath
Holds the global path to the location of the user content (by default pluginPath/shaders).
<br><br>

### FileManager:readTextfile(path)
Allows the user to parse a text file within the filePath location. The result is a string array.
<br><br>

### FileManager:readImagefile(path)
Allows the user to parse an image file within the filePath location. The result is an Aseprite Image.
<br><br>

### FileManager:listFiles(ext)
Creates a string table with all file names within the filePath that have a given extension type.
<br><br>

### FileManager:openFileFolder()
Opens the filePath in the file browser of the operating system.
<br><br>

### FileManager:getLocalPath(path)
Convert a path to a relative path to the plugins root.
<br><br>

## Client
### Client.isConnected
Holds the current state of the websocket. Already used within the client methods.
<br><br>

### Client:sendText(message)
Send a string to the server. Will only result in a basic log message.
<br><br>

### Client:sendShader(raw)
Send a shader as a string to the server and apply it to the view.
This should mainly be handled by the shader dropdown as it will not load companion scripts but may have a rare usecase.
<br><br>

### Client:sendMesh(raw)
Send a OBJ mesh as a string to the server and apply it to the view.
Should be used in conjuncture with FileManager:readTextFile() pointed at the OBJ.
<br><br>

### Client:sendFrame(frame)
Extract the image from the frame within the sprite it originated from and send it as the main image (iChannel0) to the view.
This is automatically called on user actions within Aseprite but might need to be manually called when writing a custom image exporter.
<br><br>

### Client:sendImage(data, channel, filterMode, wrapMode)
Send an image (data) into a given channel (1-3) of the view.<br>
The parameters filterMode can either be "Point" or "Linear" and wrapMode can either be "clamped" or "repeat".
<br><br>

### Client:sendPosition(posX, posX, size)
Directly set the camera position and size within the view.
<br><br>

### Client:sendRotation(rotX, rotY, size)
Directly set the camera rotation and size within the view.
The provided rotation is set in degrees.
<br><br>

### Client:waitForSeconds(seconds)
Forces lua to wait for a given time to enable external operations to keep up.
Due to how lua interacts with Aseprite it will also freeze the Editor for that time.
<br><br>

### Client:renderImage(width, height)
Asks the view to render a single frame and open it as a sprite to Aseprite.
Normally it will render within the borders of the image (so width and height should be based on the sprites width and height) but when the user is within a 3D context it will render the camera so a square size is recommended.
<br><br>

### Client:renderImages(width, height, onPrepare)
Asks the view to render multiple images and open the result as a sprite once it's done.
OnPrepare requires a function that decides if another frame should be queued. Refer to the next section for more details.
<br><br>

## Custom render exports
The extension provides a simple export functionality to render the sprite either as a single frame or it's animations with a given up scaling.
This works well enough for most scenarios but may be too limited especially when dealing with 3D renderings.
For this the client has two render methods with the simpler one just asking for a width and height.
For more complex scenarios (like rendering multiple frames or a 360° turn) we have to provide our own logic via the **onPrepare** parameter of the **Client:onRenderImages()** function.

A simple loop could look like this:
```lua
-- Set the number of loops
local count = 4

-- the onPrepare function provides an loop index
client:renderImages(width, height, function(i)
    -- If we reached our target return false to stop more frames from getting rendered...
    if i >= count then
        return false
    -- ... if not provide the view with new information and return true.
    -- Client:onRenderImage is called from outside so don't throw it in here!
    else		
	-- Provide data either by using Client:sendFrame() or by sending image data or camera updates to the view
	return true
    end
end
```