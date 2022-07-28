***

### Uploading an avatar

1. Drag & drop your avatar's .fbx file into Unity's Project window.
2. Select the avatar and it's properties will be displayed in the Inspector window. In here, do the following;
* Check the box "Legacy Blend Shape Normals"
* Click the "Rig" tab and set "Animation Type" to "Humanoid"
* Click "Apply" once done to apply your settings.

3. Drag the avatar file from the Project window into the scene Hierarchy window
4. With tha avatar selected, in the Inspector click "Add Component" and add a "GTAvatarDescriptor".<br>It will try to set itself up automatically when added, but you may need to set some properties manually:
* Head Mesh: The mesh containing your avatar's Blendshapes (blink, mouth movement, etc)
* Blink Blendshape Name: The name of the blendshape to use for blinking
* Eyes: The Left and Right eye bones to use for eye-tracking or general avatar movement

5. In the "Avatar Upload Window", enter a name for your avatar then click "Upload Avatar"
Note: If you already have an avatar with the name you entered, it will be overwritten!

The avatar should now appear in your Avatar tab in GTVR!