# Installation Guide

- Import the [dependencies](https://github.com/Frosty704/Billboard#requirements)
- Import the [latest package](https://github.com/Frosty704/Billboard/releases/)

- # KAT Install
 
![image](https://user-images.githubusercontent.com/36753686/198885787-f5699676-9de7-457e-a959-83d28b2d2486.png)

1. Head to advanced, Uncheck keyboard, and set the sync parameters to desired. I use 8. Drag in both your avatars FX Controller and Expression Parameters then install both. 
 
 ![image](https://user-images.githubusercontent.com/36753686/198885881-6c8d3960-7c6c-4491-b1cb-732655e6b3d7.png)

2. Open your avatars FX Controller and delete KAT_Visible with the delete key

![image](https://user-images.githubusercontent.com/36753686/198886026-1cee3c04-19e6-4d52-97cb-546a71551314.png)

- # FX Install

1. Open up VRLab's Avatar 3 Manager, we will be installing the billboards FX & Parameters

![image](https://user-images.githubusercontent.com/36753686/198886058-91611556-1838-4bd4-81b8-346451e2fa43.png)

2. Drag in your avatar, open up the FX Dropdown

![image](https://user-images.githubusercontent.com/36753686/198886114-b737c9c8-195a-49fa-b0a7-c26280583973.png)

3. Scroll down, click add animator to merge

![image](https://user-images.githubusercontent.com/36753686/198886140-3948d950-21b2-4178-8a42-ceee101e226a.png)

4. Drag in the Billboards FX Controller found in Frosty Billboard v3 > Menu & FX

5. Remove the zeroes 

![image](https://user-images.githubusercontent.com/36753686/198886302-f55b18e0-28b6-4507-8f97-4ff5c9dd630b.png)


6. Merge on current if you want to merge the FX Controller without making a backup. Merge on new will copy your FX Controller instead of adding it to the current one

![image](https://user-images.githubusercontent.com/36753686/198886224-d5ec321d-d560-4531-b3a4-33dd3e082184.png)

- # Parameter Install

1. In Avatar 3 Manager, open the parameters tab

![image](https://user-images.githubusercontent.com/36753686/198886399-40beb180-32d1-4aa4-89b2-8f1133c36cfd.png)

2. Drag in the Billboard parameters found at Frosty billboard v3 > Menu & FX

![image](https://user-images.githubusercontent.com/36753686/198886453-1035f61d-fd76-44cb-be7e-d77730b1eba1.png)

3. Copy Parameters

- # Menu Install

1. Open your avatars Menu
2. Add a new control, name it Billboard Controls, set the Type to Sub Menu

![image](https://user-images.githubusercontent.com/36753686/198886553-feb609d8-9504-4203-a1c8-3b9c8ccc8f21.png)

3. Drag in the icon found at Frosty billboard v3 > Resources > Icons

![image](https://user-images.githubusercontent.com/36753686/198886653-17e8dd9e-61ab-446b-ac0b-63396dc81f33.png)

4. Drag in the submenu found at Frosty billboard v3 > Menu & FX 

![image](https://user-images.githubusercontent.com/36753686/198886702-ef85dc82-4147-4ee6-b416-d2c44edbd724.png)

- # Prefab Install

If using with [ThatFatKidsMom Avatar Scaler](https://thatfatkidsmom.gumroad.com/l/dbezuo), refer to this- https://github.com/Frosty704/Billboard/wiki/Extra-Information#usage-with-thatfatkidsmom-avatar-scaler

1. Drag the prefab in Frosty billboard v3 to your avatar root

![image](https://user-images.githubusercontent.com/36753686/198886804-da2e8de9-123b-4b99-9abc-80413edba8c0.png)

2. Unpack the prefab

![image](https://user-images.githubusercontent.com/36753686/198886879-66c97560-1743-4ade-9e31-7d453236af98.png)

3. Navigate to KAT_Text_AttachmentPoint

![image](https://user-images.githubusercontent.com/36753686/198886991-36881486-965d-4d0a-9979-9d64e9fae0c5.png)

4. Drag in your avatars neck bone. In my case it was in Armature > Hips > Spine > Chest > Neck

![image](https://user-images.githubusercontent.com/36753686/198887043-95f28d7a-6166-4619-9f23-ce7e4c517f1e.png)

5. Uncheck Is Active under the parent constraint, and edit the position of KAT_Text_AttachmentPoint to your liking. When you are happy with the position, don't forget to click Activate

6. Navigate to R_wrist_KAT_Text_AttachmentPoint

![image](https://user-images.githubusercontent.com/36753686/198887173-5b1147ba-fc12-4c27-a4d3-941e9d6f6389.png)

7. Drag in your avatars right hand/right wrist bone. In my case it was in Hips > Spine > Chest > Right shoulder > Right arm > Right wrist

![image](https://user-images.githubusercontent.com/36753686/198887222-d16e9a0c-567b-4ac1-998b-43866adb67c0.png)

8. Navigate to KillFrenzyAvatarText > Constraint. In the inspector, set the parent constraint sources of KAT_Text_AttachmentPoint to 0 and R_wrist_Kat_Text_AttachmentPoint to 1

![image](https://user-images.githubusercontent.com/36753686/198887273-3496512b-c2e9-455f-a513-06cf6e354890.png)

![image](https://user-images.githubusercontent.com/36753686/198887305-b1ae37f8-0e2c-471d-b945-181183e292e6.png)

9. Navigate to R_wrist_KAT_Text_AttachmentPoint

10. Uncheck Is Active under the parent constraint, and edit the position of R_wrist_KAT_Text_AttachmentPoint to your liking. When you are happy with the position, don't forget to click Activate

11. Navigate to KillFrenzyAvatarText > Constraint. In the inspector, set the parent constraint sources of KAT_Text_AttachmentPoint to 1 and R_wrist_Kat_Text_AttachmentPoint to 0

![image](https://user-images.githubusercontent.com/36753686/198887296-db480199-c4ec-4507-b9e0-df2636535800.png)

12. Navigate to Frosty Billboard v3 > Resources > World Constraint. Drag Reset Target to your avatars root and unpack it
13. Select Container (under world constraint) and drag Reset Target into sources

![image](https://user-images.githubusercontent.com/36753686/198887481-42e9bb3e-4761-4880-b2e0-a856e9a2e38c.png)

- # If you want the hip activation and hide behind back feature follow these steps
1. Navigate to Frosty Billboard v3
2. Drag in Back Hide to your avatars Spine bone. Unpack the prefab & resize the contact receiver if you'd like

![image](https://user-images.githubusercontent.com/36753686/198887572-a5f314f8-43ce-4bbc-9ccc-acfd8846e3a9.png)


3. Drag in Hip Grab to your avatars Right leg or Hip bone. Unpack the prefab & resize the contact receiver if you'd like

![image](https://user-images.githubusercontent.com/36753686/198887649-039df735-231d-4494-91b4-51c05cc98789.png)

- # You are done! Test it with [Lyuma's emulator](https://github.com/lyuma/Av3Emulator/releases) to make sure it works
