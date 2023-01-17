# Unreal Engine without additional app
**Important! This feature only works on 64bits Windows!**

This is an experimental feature. Might have a lot of bug.

Please open an [issue](https://github.com/SpookyCorgi/phiz/issues) if you face any problems

## Setup up guide

1. Download the latest release of [**phiz-plugin-embedded**](https://github.com/SpookyCorgi/phiz/releases) for your Unreal version. Unzip it.
2. Copy the ***Plugins*** folder into your { project root } (usually at Documents/Unreal Project/Project Name/)
3. Copy everything in the ***Content*** folder into **your project Content folder** ({ project root }/Content/)

### For metahuman

4. Open your metahuman blueprint and navigate to **Face** component.

    ![image](https://user-images.githubusercontent.com/37282156/212817085-bc3f2dd7-e78d-4486-b82c-aebd31e4ae15.png)
5. In the details panel, find the Animation section and set the following.

    - Animation Mode: **Use Animation Blueprint**
    - Anim Class: **AnimBP_MH_Node**
    
    ![image](https://user-images.githubusercontent.com/37282156/212817466-ceabdb47-3527-461c-b291-759d20496c2b.png)
6. Go back to your level and drag **BP_Node** in the *PhizAssets* folder into your level

    ![image](https://user-images.githubusercontent.com/37282156/212818081-19417d39-e809-4ba3-8940-240bf475da7f.png)
    
7. Copy the **8 character code** from the website and paste it to the **ID** section in BP_Node's details panel.
    
    ![image](https://user-images.githubusercontent.com/37282156/212818380-88120db3-52cc-4f6f-8c74-5a1be3f80ecf.png)
    
8. Run you scene! If this is the first time running, **accept the prompt popup asking for Node js access**.

    If you see texts printed out like the following picture in you scene you should see your metahuman moving :)

    ![image](https://user-images.githubusercontent.com/37282156/212818741-01d6abed-9708-4c76-a778-807220ec2afd.png)

## FAQ
- **Nothing happens when I clicked play what's wrong?**

    If you see *"LogTemp: Error: Main script connection error! Likely crash, stopping main script."* in your log, that's a known bug from NodeJs Unreal plugin this example is using. Restart your scene a couple times and then it might work.

- **Everything is connected but my metahuman isn't moving**

    Are you active on the website right now? If you are on mobile and accidentally turn off your screen, refresh the page and paste the new code again.

- **No ID set**

    You forgot to put your ID in the BP_Node