***

# Creating a world

This page will guide you through creating a basic world and uploading it to GTVR.<br>
This guide assumes you've just completed the [Setting up the development environment](https://github.com/Gama-Tech/GTVR-WIKI/wiki/Setting-up-the-development-environment) guide.

<br>**Note:**<br>There are plans to add a networked scripting language to GTVR later on.<br>As GTVR is currently only in the alpha stage this is still a while off.<br>
Basic networked components such as video players and buttons will come first.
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

Firstly, we need to remove the **"Main Camera"** from the Scene.<br>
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

The World Spawn should now appear in your scene like so:
<br>![image](https://user-images.githubusercontent.com/80988054/191534755-494adbeb-32d9-4e24-bd63-97c8ed8282a8.png)


<br> The circle represents the position that players will spawn in at.<br>
The arrow represents the direction they'll face when they spawn in.<br>
The headset represents the default avatar height.<br><br>

You can position the World Spawn wherever you like.<br>For now, just ensure it's on top of the plane you created.<br><br>

## Uploading your World

Now that your world has all of the basics (no camera, a light, a floor and a spawn point) it's ready to upload!
* At the top of Unity, select **"Gama-Tech -> World Upload Window"**<br><br>
![image](https://user-images.githubusercontent.com/80988054/191536220-62b12f37-a596-428e-8563-ecfae6d3c100.png)
<br><br>
You should now see the following window appear:<br><br>
![image](https://user-images.githubusercontent.com/80988054/191536464-51666645-cf09-4fff-974c-254d9831877a.png)
<br><br><br>
* Click **"LOG IN"** to open the Log In window and enter you Gama-Tech account credentials
* Once logged in, Click **"Build World"**<br>

Once your world has finished building you'll be presented with the following screen:<br><br>
![image](https://user-images.githubusercontent.com/80988054/191538076-21365aaf-9ff6-4f20-b486-48785a961503.png)
<br><br><br>
* Name: The name of your world. (This can only include Letters, Numbers, Spaces and Underscores)
* Description: A description of your world (Max length of 512 characters)
* World Privacy: Public worlds are visible to anyone in the World Search. Private Worlds are only visible to you, but you can still invite friends.
* Thumbnail: The preview image for your world. You can move the **"THUMBNAIL CAMERA"** in the Hierarchy anywhere you'd like.

<br><br>
Once you've entered all of the details for your world, click "Upload" to start the upload process!<br>
Once the upload is done, you can visit your world in GTVR!<b>
Simply open your menu, navigate to **"Worlds -> Private"** and click **"Create Private Instance"**


# Conclusion

You now know the basic building blocks of a GTVR world!<br>
As you can see, they're designed to be extremely simple to set up.<br>
This should be enough for you to;<br>
* Create worlds from pre-made scenes from Unity's Asset Store
* Convert worlds created for other platforms (your own, from Booth, etc)
* Create your own worlds by importing your own assets
