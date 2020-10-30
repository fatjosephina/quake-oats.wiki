# 10/6/2020 Deciding What to Do For the Project
Deciding what I should make for this project was difficult for me because I am not well-versed in FPS games. So, I have no idea what sort of elements will feel balanced or unbalanced. Everything will be a learning process for me. But, since I do not know FPS games that well, I decided to take inspiration from other games. First of all, I wanted to take inspiration for what the Quake assets would allow me to create. Originally, I wanted to do an outdoors level (which my level may still have some aspects of this), but I wasn't sure what kind of assets the Quake editor would have for this. Quake itself has a creepy, dark vibe, and I wanted to encourage and reflect that in my level. I was also inspired by non-FPS games that I knew. When coming up for the idea for the level, I thought it might be cool to make a level similar to one of my favorite video game levels of all time: Arbiter's Grounds from The Legend of Zelda: Twilight Princess. Although Zelda is not an FPS game, I felt that the same things that made that level fun, such as movement and the dark feeling of the level, could be fun in an FPS level as well. So, I went with a dungeon theme. Upon looking up synonyms for "dungeon" to incorporate into my level title, I discovered the concept of an oubliette, which also helped lead me in my level design process.
# 10/7/2020 First Pass on 2D Top Down
I created a rough draft of a layout for the level. The bottom floor especially looks like it may be a little big for two to four players, so I will probably iterate on this layout. When creating this level, I wanted to stick with the theme of a dungeon while still creating a fun level. That's why the bottom level has many areas such as prison cells, a corridor, a maze, and "torture areas" which are interconnected. I used windows and ledge to limit the flow of the level. The windows allow for a player on one level to simply drop down to a lower level, but the player on a lower level must jump up to reach it. This prevents people from just camping the trap door and killing the first person who falls down. There is also a lot of cover spread throughout the level, which usually also has an in-universe purpose. For example, in the prison cells there is a bed and a toilet for each, which can provide cover from fire. The top floor is much smaller and encourages a lot of flanking and close-quarters combat due to how easy it is to navigate (small size + simplicity). [Bottom Floor](https://user-images.githubusercontent.com/55261891/95303366-b73fa080-0848-11eb-8b6b-89b719fb1596.png),
[Top Floor](https://user-images.githubusercontent.com/55261891/95303385-bad32780-0848-11eb-99c1-78777a97e559.png). Link to full top down [here](https://github.com/fatjosephina/quake-oats/wiki/2D-Top-Down-Map).
* ![Bottom Floor](https://user-images.githubusercontent.com/55261891/95303366-b73fa080-0848-11eb-8b6b-89b719fb1596.png)
* ![Top Floor](https://user-images.githubusercontent.com/55261891/95303385-bad32780-0848-11eb-99c1-78777a97e559.png)
# 10/9/2020 Reworking 2D Top Down
I felt that the old 2D map had a bottom floor that was much too large for two-to-four players, so I reworked it to keep the same concepts but be smaller. Regions such as the maze and corridor are still there, but in a different format. The prison cells have been reworked so that there are only two. I also slightly changed the top floor to better match the legend. [Bottom Floor](https://user-images.githubusercontent.com/55261891/95644629-8ac09a00-0a7d-11eb-917a-9ddf40207528.png), 
[Top Floor](https://user-images.githubusercontent.com/55261891/95644628-8a280380-0a7d-11eb-9306-ab1946276067.png). Link to full top down [here](https://github.com/fatjosephina/quake-oats/wiki/2D-Top-Down-Map).
* ![Bottom Floor](https://user-images.githubusercontent.com/55261891/95644629-8ac09a00-0a7d-11eb-917a-9ddf40207528.png)
* ![Top Floor](https://user-images.githubusercontent.com/55261891/95644628-8a280380-0a7d-11eb-9306-ab1946276067.png)
# 10/12/2020 Creating the Level Greybox
While creating the level for my Greybox I encountered a variety of problems. One was that my level was initially too small for the player to properly navigate through. I resolved this simply by making it wider. Another challenge was that the level was having trouble compiling, but I resolved this by using the non-Github copy of the compiler. I also encountered the question of whether to use platforms or an elevator (called platform in game, but it is a moving elevator) to move between the levels. I settled on using the elevator, because the platforms would feel to cramped and elevators felt more fun to me in game. Fun is the most important factor when creating a level.
# 10/12/2020 Video Walkthrough
[![YouTube thumbnail](https://user-images.githubusercontent.com/55261891/97744111-afc08f80-1ab4-11eb-8676-ff1a022ce666.png)](https://youtu.be/JdQQswMk2n8)
Click the thumbnail to view the video.
I created a video walkthrough of my Quake map. It is linked above. I explain some of my design decisions in the video. My level is close quarters and feels scary, but the flow should help to guide the players through the level and between the two floors.
# 10/17/2020 Getting the Map Textures to Work
During testing, I could never get the map's textures to work in the compiler. They would show up in a black-and-white checkerboard pattern. This and the lighting in my level caused some issues when playtesting in multiplayer as well. Thanks to help from @xaGe from the Quake Mapping Discord, I was able to get the textures to finally work, although they are a bit blurry. However, since these are not the final textures I have to decided to deal with this problem later. My issue was with the path type when I uploaded the texture. I could've sworn that I chose absolute, but instead I chose another option which was completely useless when compiling the map.
![image](https://user-images.githubusercontent.com/55261891/96359045-b07c1d80-10d3-11eb-902a-73b41a275ef8.png)
# 10/21/2020 Playtest Feedback
Today I playtested my level in multiplayer alongside several other players. The other players then evaluated the level using a survey I created on Microsoft Forms. There were 11 questions in total, which included questions such as "Please rank your overall enjoyment of the map," "How difficult was it to learn the map layout? (Low ranking = difficult, high ranking = easy)," "Did you spawn in relative safety or immediately die? (Low ranking = safety, high ranking = immediately die)," and "
How was the balance between the top level and bottom level? Did it feel fair when trying to move between the two, or was it unfair? (Low ranking = unfair, high ranking = fair)." I have created a visualization of these four variables.
![line-graph](https://user-images.githubusercontent.com/55261891/96807870-3dc5b780-13dd-11eb-9334-a0f9a94862f3.png)
Some negative points that many of the playtesters (including myself) noticed:
* The grenade launcher was overpowered and could be used to camp the elevator easily
* The staircase was blocky and required too much jumping
* The spaces are too small and it is too easy to hit the architecture when walking around
* The two levels should have more interconnectivity

The top floor in particular also incited a wide variety of responses:
* The top floor was smaller, therefore easier to learn, and therefore more fun
* The top floor was easy to camp once you were up there because there was only one way up
* The top floor was easy to get stuck in and have a hard time finding other players

Some positive points which players noticed:
* The weapon choices were good
* The small nature of the map was good
* The circular pattern of the bottom of the map was good
# 10/22/2020 Changing the Map Based on Feedback
I changed my map quite a bit based off the feedback I received. Here is what I did:
* Made another elevator and separated the elevators
* Added trap doors in top level to go downwards
* Made the level much larger and spaced out geometry
* Fixed the staircase issue
* Made the grenade launcher more difficult to access by hiding it in a maze

Before pictures:
![OublietteIt3](https://user-images.githubusercontent.com/55261891/96835585-682d6a00-1409-11eb-9a7f-1c86d4f7ef0a.png)
![OublietteIt4](https://user-images.githubusercontent.com/55261891/96835594-6a8fc400-1409-11eb-8150-7457a298813a.png)

After pictures:
![OublietteIt5](https://user-images.githubusercontent.com/55261891/96835795-ab87d880-1409-11eb-8ba4-a3ad9159746f.png)
![OublietteIt6](https://user-images.githubusercontent.com/55261891/96835801-ad519c00-1409-11eb-8753-a102c34e71c1.png)
# 10/22/2020 Adding Architectural Details
Since my level has a dungeon/torture theme, I added architectural details which reflected this. This includes spikes at the end of platforms, prison bars, and water in the corridor part of the level. These changes also contribute to the gameplay. For example, the prison bars allow the player to see the grenade launcher and know that it exists. I added clip textures along the bars so that the player does not get stuck on them. These changes only affected the bottom floor of the level.

Before picture:
![OublietteIt6](https://user-images.githubusercontent.com/55261891/96835801-ad519c00-1409-11eb-8753-a102c34e71c1.png)

After picture:
![TheOubliette7](https://user-images.githubusercontent.com/55261891/96857411-940a1900-1424-11eb-8e96-152f138af095.png)
# 10/22/2020 Second Round of Playtesting Feedback
We did a second round of playtesting after I changed my map and another group took the survey. Here are the results.
![2line-graph](https://user-images.githubusercontent.com/55261891/96948405-3371ef00-14ab-11eb-876a-99bbb2b9b4d0.png)
The results for the 1st and 4th questions improved, while the 2nd and 3rd questions went down. However, all the players who had played the previous version of my level seemed to enjoy this one more.
This was the only complaint which most players mentioned:
* The stairs in the sewer area were a little awkward (I plan to fix this by turning them in a different direction instead of making them jut out, and also by adding a wall to stop the player from falling off of the platform that they lead into)

Other negative feedback by other players included:
* Add some armor pickups (I will do this)
* Some hallways could still be opened up a bit more (I plan to open up the maze a little more as well as part of the upper level)
* The lone trapdoor in the upper area was too small (I will expand it)
* The weapon which required traversing trap doors to get was not the most useful weapon (Whether or not I will change this depends on further testing, I feel that the other guns may not present enough of an incentive to traverse the maze)
* Players sometimes spawned facing the wall (I will fix this)

Other things that I noticed:
* It was easy to get killed at spawn in one of the spawns (I will rotate the spawn so it is not so out in the open)
* The elevators were not properly aligned (I will fix this)
* The area with the teleporter was a little awkward (I will fix this)

Some positive feedback:
* The maze with the grenade launcher and teleporter was fun to navigate
* The sewers were also a favorite spot for many people
* This plays better than the previous iteration
* The architectural details were neat
# 10/24/2020 Texturing and Lighting
I textured and lit the level. I was trying to go for a "Dark Ages" effect with a light modernized undertone. Lighting was difficult, but I think that I ended up with some decent lighting throughout the level which is not too bright or too dark. The following screenshot shows the sewer, which is the darkest region of the level. I wanted it to feel the darkest as it is a sort of backway, it is the physically lowest point in the level, and to go with the sewer theme. The three exits are meant to shine light into the sewer, and make the player want to head towards the exits. The mood is dark, but the shining light should give hope to the players.
![TheOublietteScreenshot](https://user-images.githubusercontent.com/55261891/97080713-1e887f00-15c3-11eb-8b3b-6f01a3035a4f.png)
# 10/24/2020 Showcase Video
* [![YouTube thumbnail](https://user-images.githubusercontent.com/55261891/97744438-39705d00-1ab5-11eb-8080-88cc05ad99a4.png)](https://youtu.be/q78pNNd4fCw)
* Click the thumbnail to view the video.
* Today I created a YouTube video showcasing my level. I think I was able to evolve my level a sufficient amount and I learned a bit more about what feels good in a multiplayer map. Overall, the lighting was the most difficult aspect of creating the level. The lights were always way too bright or there would be large pitch black patches in unrealistic areas. But, I got most of the level looking good, and it looks better in-game than what is shown in the video. It was very useful to gage people's reactions to my level over time and that also helped me a lot in the design process. In conclusion, I am satisfied with my level, The Oubliette.