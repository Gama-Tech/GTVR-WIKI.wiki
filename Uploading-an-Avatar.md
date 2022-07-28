### Installing Unity:

1. Download and install the Unity Hub: [https://unity3d.com/get-unity/download](https://unity3d.com/get-unity/download)
2. Once the Unity Hub is installed, click here to download the current GTVR Unity version: [Unity 2021 LTS](unityhub://2021.3.5f1/40eb3a945986)



***


### Creating a Unity Project:

1. Open Unity Hub and select "New Project".
2. Ensure "Editor Version" is 2021 LTS, and select "3D" for the project template.
3. Enter a project name (eg. "GTVR Avatar") and click "Create Project".


***


### Installing the GTVR SDK:

1. Download the GTVR SDK here: LINK NOT YET AVAILABLE
2. Double-click the downloaded file to open the Import window.<br>
Ensure all of the files are selected then click Import.<br><br>
![image](https://user-images.githubusercontent.com/80988054/181554744-54875b0b-0f04-43c4-82d9-7b8e330991b2.png)

3. Once imported, please allow a minute for the SDK to set up your project.<br>When "Checkup Complete!" is printed in the Console you're all set up!<br><br>![image](https://user-images.githubusercontent.com/80988054/181561992-7b6e7bf5-79bb-4539-80b8-101b0093634f.png)

3. At the top of Unity, click "Gama-Tech" then "Avatar Upload Window"
4. In the upload window, log into your Gama-Tech Account. You can create one here if needed: [Gama-Tech](https://www.gama.tech)
5. Once logged in, the "Upload Avatar" option will appear and you're ready to create an avatar.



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
