**Important! This feature only works on 64bits Windows!**

This is an experimental feature. Might have a lot of bug.

Please open an [issue](https://github.com/SpookyCorgi/phiz/issues) if you face any problems

# Table of Contents
- [Setup](#setup-up)
- [For metahuman](#for-metahuman)
- [For non-metahuman](#for-non-metahuman)
    - [Setup animation blueprint](#setup-animation-blueprint)
    - [Setup the scene](#setup-the-scene)
- [Mocap time!!!](#mocap-time)

# Setup up

1. Download the latest release of [**phiz-plugin-embedded**](https://github.com/SpookyCorgi/phiz/releases) for your Unreal version. Unzip it.
2. Copy the ***Plugins*** folder into your { project root } ({ project root } is usually at Documents/Unreal Project/Project Name/)
3. Copy everything in the ***Content*** folder into **your project Content folder** ({ project root }/Content/)

# For metahuman
The assets includes prebuild assets for metahuman. It'll only takes you 10 seconds to set it up.

4. Open your metahuman blueprint and navigate to **Face** component.

    ![image](https://user-images.githubusercontent.com/37282156/212817085-bc3f2dd7-e78d-4486-b82c-aebd31e4ae15.png)
5. In the details panel, find the Animation section and set the following.

    - Animation Mode: **Use Animation Blueprint**
    - Anim Class: **ABP_MH_Node**
    
    ![image](https://user-images.githubusercontent.com/37282156/214154356-3237b2f1-e5ad-4ec2-9560-cfc18d319a1e.png)
6. Go back to your level and drag **BP_Node** in the *PhizAssets* folder into your level

    ![image](https://user-images.githubusercontent.com/37282156/212818081-19417d39-e809-4ba3-8940-240bf475da7f.png)
    
Check [Mocap time!!!](#mocap-time) for running the scene.

# For non-metahuman
This is a step-by-step guide for controlling a skeletal mesh.

In this example we are using this skeletal mesh that contains **arkit-compatible morph targets(blendshapes)** created in Ready Player Me.
![image](https://user-images.githubusercontent.com/37282156/214133072-245b0dfc-acfa-4dac-8b98-141651d8c202.png)

## Setup animation blueprint
The finished blueprint is available in the *PhizAssets* folder named **ABP_Common_Node**. Here is a step-by-step guide of creating it.

### Receive data
4. First create a new Animation Blueprint. Then select your skeleton as the target.
![image](https://user-images.githubusercontent.com/37282156/214135702-3fad23ed-7f0d-4501-b019-26db020a0c0f.png)
![image](https://user-images.githubusercontent.com/37282156/214135851-b890f7b9-cb48-47b7-9295-9efccecdf3ea.png)

5. Click on the newly created animation blueprint and navigate to the event graph. We are going to receive the mocap data here and control our animation using it.
![image](https://user-images.githubusercontent.com/37282156/214136641-1d5ed741-8952-4686-81af-68e1dc74dbb6.png)

6. Add a get actor of class node and search for "BP_Node".
![image](https://user-images.githubusercontent.com/37282156/214136780-f8462c78-691a-48b1-963b-800a362e90bd.png)

7. Drag from the execution pin of the "Get Actor of Class" node and search for "Assign on phiz". 
![image](https://user-images.githubusercontent.com/37282156/214137089-9eb688d1-7a66-4283-b89e-77a0a4a0d29b.png)
Connect the Return Value of "Get Actor of Class" and the "Target" of the node we just created.
![image](https://user-images.githubusercontent.com/37282156/214137476-ceecb2d4-6e94-4fde-892c-e692da06bb7e.png)

8. Drag from the "Phiz Anim" pin and select "Break PhizAnimationData". Then drag our the "Blendshape Data" pin and select "Break PhizBlendshapeData" 
![image](https://user-images.githubusercontent.com/37282156/214138067-28c4a2e7-0de6-4362-8ed7-ad543f7513dc.png)

Here is how the graph should look like at this point. 
![image](https://user-images.githubusercontent.com/37282156/214149528-76aa2862-ca6c-4006-b89c-ebd5461ff06f.png)
We now have access to all 52 blendshapes value and also the head rotation by all the new nodes we just created.

### Set morphtargets(blendshapes)
In this example, we use the "Set Morph Target" to control our specific character. Please use suitable nodes for your specific character.

9. Add a "Set Morph Target" node and type in the name of the morph target you want to control. Connect the corresponding pin from PhizBlendshapeData. Don't forget to also connect the execution pin from "On_Phiz_Anim_Data_Event_0" to "Set Morph Target".
![image](https://user-images.githubusercontent.com/37282156/214149751-ebd262ef-4cd6-4815-9ec2-d186480988c2.png)

If you find connecting 52 nodes manually is tiring and tedious, don't worry! The PhizBlendshapeData also provide the values in the form of map and also a string array of all the blendshape names order.

Using these two elements, we can loop through the names, find their corresponding value in the map and assign it to our animation morph targets.
![image](https://user-images.githubusercontent.com/37282156/214150583-a275f500-ed59-4c22-a979-35d28378a2ca.png)

### Set head rotation
10. Next we are going to setup the head rotation. In the example's case, the rotation coordinate doesn't match the data's. So we have to break and remake the rotator.
![image](https://user-images.githubusercontent.com/37282156/214161565-fe0c5e91-1bba-47fd-94c6-dd62fe9f00f4.png)

11. Then we create a rotator variable and set it's value.
![image](https://user-images.githubusercontent.com/37282156/214161974-bb509cac-3b67-416b-9304-58d83448b4a9.png)
![image](https://user-images.githubusercontent.com/37282156/214161996-9e5386fd-738f-49d3-ba82-de1478eff4dd.png)

12. Now move to the AnimGraph and add a "Copy Pose From Mesh" node and "Transform Modify Bone" node. Connect all of the nodes and unreal should automatically convert the pose input output data.
![image](https://user-images.githubusercontent.com/37282156/214162576-1c32ea2d-f54e-4b7e-9525-2e6b88106cfe.png)

13. Click on the "Transform Modify Bone" node. In the detail panel set the value as the following.
    - Bone to Modify: **Head**
    - Rotation Mode: **Add to Existing**
    - Rotation Space: **Parent Bone Space**
![image](https://user-images.githubusercontent.com/37282156/214163210-0d30d645-cee8-4271-a0cd-49d275bad764.png)

14. Get our headrotation variable and connect it to the transform bone node.
![Uploading image.png…]()


## Setup the scene
Now the animation blueprint is finished, lets go back to our level.

10. Drag the character and **BP_Node** in the *PhizAssets* folder into the scene.
![image](https://user-images.githubusercontent.com/37282156/214135192-7a0f138a-83e8-4623-93b0-bb5332b56d97.png)

11. In the details panel of the SkeletalMeshActor, find the animation section and set it as the following
    - Animation Mode: **Use Animation Blueprint**
    - Anim Class: **The blueprint we just created** or **ABP_Common_Node**

![image](https://user-images.githubusercontent.com/37282156/214151173-48f86977-2db4-4d10-b986-5d52af59a1c3.png)

# Mocap Time!!!
Go to [Phiz Website](https://www.phizmocap.dev/) on your prefer device.

Click on the BP_Node. Find the id column and paste the 8 character code the website gave you (ig, p-xxxxxx)

![image](https://user-images.githubusercontent.com/37282156/214151505-56e387ae-a2b4-4ec3-a933-3f6ff36a08d7.png)

Press play! If this is the first time running, accept the prompt popup asking for Node js access.

If you see texts printed out like the following picture in you scene you should see your metahuman moving :)

![image](https://user-images.githubusercontent.com/37282156/214156995-5a491d3d-f268-4ca7-9555-a78a73ffb7ea.png)

Important! Due to a unsolved bug in the dependency [NodeJs-Unreal](https://github.com/getnamo/NodeJs-Unreal), the first time you play the scene after you open the editor, there might be nothing happen and you will see error log like this in the output log.

![image](https://user-images.githubusercontent.com/37282156/214152948-ce8d7429-adba-4961-9e04-f17abf7ec9e4.png)

If this happens, just stop the scene and replay it again. It should be working from now on until next time you close your editor
![ezgif com-gif-maker](https://user-images.githubusercontent.com/37282156/214164934-e799583b-8a9f-4799-a3b4-e2f6db4a497d.gif)


# FAQ
- **Nothing happens when I clicked play what's wrong?**

    Play the scene again. (Might be the bug described in the [Mocap Section](#mocap-time)) Or check the unreal log to see what's run.

- **Everything is connected but my metahuman isn't moving**

    Are you active on the website right now? If you are on mobile and accidentally turn off your screen, refresh the page and paste the new code again.

- **No ID set**

    You forgot to put your ID in the BP_Node

- **The log says outdated version**
    Please download the latest release.

