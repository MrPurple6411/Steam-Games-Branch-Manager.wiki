Welcome to the Steam-Games-Branch-Manager wiki!

Got tired of manually creating game copies and setting up symlinks for different game branches.
So I took this weekend and made an app 

![image](https://user-images.githubusercontent.com/7858500/154934584-d57eda6c-a95f-42a5-bae4-00a3863a14fb.png)

First you Input the Name you want to Set for your game and press the Add Game Button

![yoK138la7o](https://user-images.githubusercontent.com/7858500/154934767-d1ef5361-85d1-4cfe-81e2-052c24d822e0.jpg)

Then you select the game folder from the common dir.

![Steam_Games_Branch_Manager_vQJHMvYuae](https://user-images.githubusercontent.com/7858500/154934951-988bbc32-caeb-4f92-967a-3f393ba25dc5.jpg)

Then you select the .acf file for the game from the steamapps folder. In order to find the correct one you need to get the steam app id like this 

![image](https://user-images.githubusercontent.com/7858500/155162331-ae4ec879-23fd-491d-af39-eaaba8c8e012.png)
![image](https://user-images.githubusercontent.com/7858500/154935042-e2cc7b9e-0755-4e9d-b402-03783b6b1e7e.png)

And it will then prepare by Moving the original game folder and acf file into a new folder and making a symlink to it from the there 

![image](https://user-images.githubusercontent.com/7858500/154935403-730be6c9-b101-4cb5-af28-097e932cefb5.png)
![image](https://user-images.githubusercontent.com/7858500/154935435-d9c829e9-f7aa-4d88-b3d6-06ae1b98a643.png)

After that you can input the name of the first branch you want to create and press Create Branch and it will start copying the original branch into the new branches folder.

![zui4autQLG](https://user-images.githubusercontent.com/7858500/154935668-be1d0b8a-5a50-4d5a-a976-13670f421d92.jpg)
![Steam_Games_Branch_Manager_3x4AWm39cv](https://user-images.githubusercontent.com/7858500/154935785-746b2601-0ec3-43f0-8b87-f85b2e977a31.jpg)
![Steam_Games_Branch_Manager_2l5tAwF4r0](https://user-images.githubusercontent.com/7858500/154935798-44e5b6a9-8ea7-43db-9edc-ea5c26b981c1.jpg)

When it is done copying it will add that branch to the Branches list where you can then select it to change to using that Branch.

![image](https://user-images.githubusercontent.com/7858500/154936209-1052d4be-4b67-424c-a60d-2e0b16fdb698.png)


You can enable or disable branches by clicking then in the branches list. If no branch is selected it will use the original backup that was made when you added the game.

![image](https://user-images.githubusercontent.com/7858500/154936496-c910b87b-e448-4af5-a37f-bc4bb5a5b626.png)
![image](https://user-images.githubusercontent.com/7858500/154936534-30309323-9683-4455-8cf7-cde16da5a4d9.png)

Selecting a Branch and then Hitting the Delete Button Under the Branches list will delete ONLY that Branch.

Selecting the Delete under the Games list will delete the currently highlighted game including all of the non original branches and then revert it back to the way it was before this program added it.


Now when you are switching a branch from the default beta to a new one.

![image](https://user-images.githubusercontent.com/7858500/155016223-4ef68a05-ade8-4a9a-be04-7af0602ff6e1.png)
![steam_dWi0OpsTsK](https://user-images.githubusercontent.com/7858500/155016349-a926c0f6-780c-4ea8-a49b-5cf2c171d5b8.jpg)

This will make steam overwrite the acf symlink with a new actual acf file that you will then need to move into your branches folder 

![explorer_Rhq5NVaCC3](https://user-images.githubusercontent.com/7858500/155016376-1b8bc886-04c5-4fef-8d57-d7791a3cfa7d.jpg)
![explorer_yfh3ZC4hDF](https://user-images.githubusercontent.com/7858500/155016384-e0ad0bf7-7d85-42d2-bf9a-a963fa6f6150.jpg)


after which you will need to toggle that branch off and then back on in this manager for it to recreate the correct symlink.
![Steam_Games_Branch_Manager_geL8gmtvFE](https://user-images.githubusercontent.com/7858500/155017111-b342f6e4-dd3f-4aef-92e0-46b99d97209d.jpg)
![Steam_Games_Branch_Manager_Rnm0E6sNeC](https://user-images.githubusercontent.com/7858500/155017114-dff66c4f-e05c-4fce-8b33-7df053e43e87.jpg)
![explorer_JGkpBtTjKP](https://user-images.githubusercontent.com/7858500/155017118-4d662eae-4ca8-4ef9-a5aa-a8cef263dd2b.jpg)

