***

# Creating a world

This page will guide you through creating a basic world and uploading it to GTVR.<br>
This guide assumes you've just completed the [Setting up the development environment](https://github.com/Gama-Tech/GTVR-WIKI/wiki/Setting-up-the-development-environment) guide.

## Creating the Scene
In Unity, a "Scene" is essentially a collection of 3D assets that make up your World. Each Scene is it's own World.<br>
A Unity project can contain multiple scenes, so you can work on more than one World per project.

Firstly we'll create a new scene for your World;

1. In the Project window, right-click and select "Create -> Folder" and name it what you'll be calling your World.
2. Open your newly created folder, right-click inside it and select "Create -> Scene", again giving it the name of your world.
3. Double-click your newly created Scene to open it.

Note:<br>
The name of the folder and Scene doesn't matter as the name of the World is set during the upload process.<br>
However, it's good practice and it will keep the project neat and make it easier to keep multiple worlds separate if you create more in the future.

***


## Setting up the Scene
Now it's time to set up the basic components needed for a world!<br>
You can see everything within a Scene in the Hierarchy window.<br>
You should see a **"Main Camera"** and a **"Directional Light"** that Unity has added by default.

Firstly, we need to remove the **"Main Camrea"** from the Scene.<br>
It isn't necessary and must be removed before the SDK will allow you to upload the world.<br>
* Right-click on **"Main Camera"** and click **"Delete"**<br>
<br>![image](https://user-images.githubusercontent.com/80988054/191533087-f997be8f-8b79-417c-95a6-2e3dbc41a9e3.png)

<br><br>
Next we'll need to add a floor for the player to stand on.<br>
* In the Hierarchy window, click the **"+"** icon and select **"3D Object -> Plane"**<br>
<br>![image](https://user-images.githubusercontent.com/80988054/191532904-fcd33840-a7b3-48bb-9cc3-91c7199f6b92.png)

<br><br>
Lastly we need to add a Spawn Point to tell GTVR where players should spawn into your world.<br>
* In the Hierarchy window, click the **"+"** icon and select **"GTVR -> Create World Spawn"**<br>
<br>![image](https://user-images.githubusercontent.com/80988054/191533605-cc6619bb-9da3-45d0-b589-71acb679af4e.png)

<br>
The World Spawn should now appear in your scene like so:
<br>![image](https://user-images.githubusercontent.com/80988054/191534755-494adbeb-32d9-4e24-bd63-97c8ed8282a8.png)

<br> The circle represents the position that players will spawn in at.<br>
The arrow represents the direction they'll face when they spawn in