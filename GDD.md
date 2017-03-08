 
# Content index 
 

1. [[Introduction|https://github.com/TinoTano/AoE_Project2/wiki/GDD#introduction]]   
1.1 [[Game concept|https://github.com/TinoTano/AoE_Project2/wiki/GDD/#11-game-concept]]   
1.2 [[Game pillars|https://github.com/TinoTano/AoE_Project2/wiki/GDD#12-game-pillars]]    
1.3 [[About the team|https://github.com/TinoTano/AoE_Project2/wiki/GDD#13-about-the-team]]    
 
2. [[Game goals|https://github.com/TinoTano/AoE_Project2/wiki/GDD#game-goals]]    
2.1 [[Game progression (campaign)    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#21-game-progression-campaign]]    
2.2 [[Game progression (match)     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#22-game-progression-match]]     
2.2.1 [[Minor goals   |https://github.com/TinoTano/AoE_Project2/wiki/GDD#221-minor-goals]]    
 
3. [[Game elements      |https://github.com/TinoTano/AoE_Project2/wiki/GDD#game-elements]]    
3.1 [[Gameplay loop|https://github.com/TinoTano/AoE_Project2/wiki/GDD#31-gameplay-loop]]          
3.2 [[Resources|https://github.com/TinoTano/AoE_Project2/wiki/GDD#32-resources]]    
3.3 [[Troops|https://github.com/TinoTano/AoE_Project2/wiki/GDD#33-troops]]         
3.3.1 [[Villagers   |https://github.com/TinoTano/AoE_Project2/wiki/GDD#331-villagers]]      
3.4 [[Structures     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#34-structures]]    
3.4.1 [[Building structures    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#34-structures]]     
3.5 [[Upgrades     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#35-upgrades-and-technologies]]    
3.6 [[Map and terrains    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#36-map-and-terrains]]     
 
4. [[New features      |https://github.com/TinoTano/AoE_Project2/wiki/GDD#new-features]]    
4.1 [[Campaign map      |https://github.com/TinoTano/AoE_Project2/wiki/GDD#41-campaign-map]]    
4.1.1 [[Two factions campaign (not confirmed)     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#411-two-faction-campaign-not-confirmed]]    
4.2 [[Heroes     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#42-heroes]]    
4.2.1 [[Hero Skills (not confirmed)    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#421-hero-skills-not-confirmed]]    
4.3 [[Request alliance      |https://github.com/TinoTano/AoE_Project2/wiki/GDD#43-request-alliance]]    
4.3.1 [[Free peoples       |https://github.com/TinoTano/AoE_Project2/wiki/GDD#431-free-peoples]]    
4.3.2 [[Sauron Army          |https://github.com/TinoTano/AoE_Project2/wiki/GDD#432-sauron-army]]    
4.4 [[Squads    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#44-squads]]    

5. [[Storyline    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#storyline]]    
5.1 [[Game narrative|https://github.com/TinoTano/AoE_Project2/wiki/GDD#51-game-narrative]]    
 
6. [[Navigation     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#navigation]]    
6.1 [[Game menus      |https://github.com/TinoTano/AoE_Project2/wiki/GDD#61-game-menus]]    
6.2 [[Starting the game (Campaign)    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#62-starting-the-game]]     
6.3 [[Setting the match (Skirmish)    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#621-setting-the-match-skirmish]]     
6.3.1 [[Match resolution     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#63-match-resolution]]    
 
7. [[AI and enemies     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#ai-and-enemies]]    
7.1 [[AI flow diagram     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#71-ai-flow-diagram]]    
 
8. [[User Interface (UI)     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#user-interface-ui]]     
8.1 [[Match UI components     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#81-match-ui-components]]     
 
9. [[Tables     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#tables]]    
9.1 [[Legend|https://github.com/TinoTano/AoE_Project2/wiki/GDD#91-legend]]  
9.2 [[Troop table (Free peoples)     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#92-troops-table-free-people]]  
9.3 [[Troop table (Sauron army)     |https://github.com/TinoTano/AoE_Project2/wiki/GDD#93-troops-table-sauron-army]]     
9.4 [[Structure table (Shared)    |https://github.com/TinoTano/AoE_Project2/wiki/GDD#94-structures-table-shared]]    
9.5 [[Terrain table      |https://github.com/TinoTano/AoE_Project2/wiki/GDD#95-terrains-table]]    
 
 
 
# Introduction 
### 1.1 Game concept   

AoE: LOTR is a strategy, isometric view PC game. The gameplay focuses on building edifications and troops in a map in order to control the territory while competing with AI or other players with the same goal. 

Although the core mechanics of the AoE saga will be kept, AoE: LOTR includes several new features like heroes, terrains or squads. The game is also set in a completely new environment based on the LOTR books. 
 
### 1.2 Game pillars  

The following are the main focus and target of the team to accomplish while developing the game: 

* **Replayability**: the game will allow to enjoy different experiences in every match and a very long-lasting useful life. 
* **Diversity**: all players will find a faction, tactic and style that fits their preferences, as well as engage themselves into the discovery of a wide spectrum of game items. 
* **Challenge**: easy to learn, hard to master. AI will be implemented so players must use cunning and smart tactics to achieve victory.  
* **Immersion**: maps based in the movies scenes, totally new factions, troops and buildings and OS music so the game transports the player into the LOTR world. 
 
### 1.3 About the team

We are Nemesis Studios, a team of young developers currently studying in UPC DDV grade. Our staff is composed by six members in different roles inside the studio.
 
# Game goals     
### 2.1 Game progression (campaign)

Once the player has entered campaign mode, set options at will and started a new game, he will appear in the Campaign Map. The CM features seven regions of the LOTR environment: Gondor, Rohan, Eriador, Arnor, Rhovanion, Rhun and Mordor. 

Players will start the game owning Gondor region. The goal of the campaign is to conquer every region of the map, being Mordor the last and more difficult to beat. If Mordor is conquered, the campaign has been beaten.  

_Deep and detailed explanation on how the campaign map works in section 3.1 of this document._
 
### 2.2 Game progression (match) 

The ultimate goal for the player in the match is to destroy the spawning base of the enemy. If done so, the remaining player wins the match. The match is lost if your own spawning base is destroyed. 

Players start controlling a town center in a zone of the map, usually as far as possible to the enemy factions, as well as five villagers. Near the town center there will be located resource pools, always granting at least 1000 units of each resource. Player is expected to gather those resources and start creating his first buildings and troops.

### 2.2.1 Minor goals

The following goals can be completed in order to strengthen the player's position, although none is mandatory to win the match. 

* **Rise armies and hero levels**: It is critical to spend resources in troops and heroes to defend controlled territory and attack enemies. As the number and strength of allied forces increases, the chance to engage successful confrontations rises. 

* **Gather and control resources**: resources are the main engine to progress in the match, being directly related to the summoning of units and buildings. The greater the resource exploiting of a player, the faster he will able to raise troops and build edifications. 
 
* **Explore the map**: knowing the layout of the map provides significant advantage to a player, as he's able to find resources, ambush points or notable locations easily and profit them. 
 
* **Research technologies and upgrades**: upgrades increase stats of structures and troops, while technologies unlock higher tier ones. Both are crucial to be able to face enemy troops. 

#  Game elements 

### 3.1 Gameplay loop

In the diagram below it can be seen the minimal core elements of the game, and their relation inside the gameplay loop. 


![gameplay loop](http://i.imgur.com/s1wZyvz.png)

In the following sections ,each one of the core elements and it's purpose inside the gameplay will be described in detail. 
 
### 3.2 Resources

In order to spawn new troops and buildings, players must spend stored resources. In order to obtain those resources, there must be villagers assigned to the gathering of a resource pool, slowly exploiting it and adding the obtained profit to the stores. 

A resource pool is an item in the map which contains an specific amount of a certain resource. Resource pools can be exploited by any faction nonetheless the type or location, but only by villagers.  

Several villagers can exploit the same resource working in different pools, but only gold  and stone pools can be exploited by more than a villager at once. 

To store the resource and thus being able to spend it, villagers must reach the nearest town center or a resource-specific structure while carrying the exploited resource. 

Food pools are wildlife and thus, creatures. Those must be killed before being able to exploit the resource. Although any kind of defeated wildlife will provide food, creatures specifically spawned near the town center at the beginning of the match will be inoffensive. 

Gathering speed is directly related to the proximity of the pools to the town center, the amount of workers assigned to exploit it, and the gathering speed of the villagers which can be increased via technologies and upgrades. 

![resource table](http://i.imgur.com/GwUPuPj.png)
 
It can be seen in the table above than food features low abundance, and RP none. The reason is because abundance on the table refers only to the amount of pools in the map at the start of the match. Both food and RP are expected to be obtained, by building farms and RP granting structures, respectively. 
 
### 3.3 Troops

Troops are characters under player's control, able to travel and discover the map and damage enemy troops and structures. Troops are created spending resources, mostly food. FOW will clear in the area around any controlled troop. 

To summon a unit it is needed: have built the corresponding military building, have the troop unlocked,  have the required amount of resources and wait a certain amount of time (troop cooldown). 

There's a limit on how many spawned allied troops are in the battlefield, which is based in the number of habitations built. Each habitation allows ten troops, to a hard limit of 150 troops. 
 

_Troop specific stats are displayed in the sections [[9.2|https://github.com/TinoTano/AoE_Project2/wiki/GDD#92-troops-table-free-people]] and [[9.3|https://github.com/TinoTano/AoE_Project2/wiki/GDD#93-troops-table-sauron-army]] of this document._ 

![Imgur](http://i.imgur.com/tBzmihp.png)

_Some idle troops with different types and aesthetics_
 
### 3.3.1 Villagers

Villagers are troops available to all factions with the ability and specific purpose of gathering resources and building edifications, being to only troop able to do so. Villagers are able to fight, but they are extremely weak and will die quickly when engaged in combat with combat-focused troops. 

Villagers take a critical role in the game, as they are the one and only way of gathering resources. The number of not idle villagers will directly relate to the amount of resources gained per second. 

![Imgur](http://i.imgur.com/41WXUR6.png)

_Villagers gathering resources_
 
### 3.4 Structures

Structures are static buildings controlled by the player that provide several functions: summon troops, buy upgrades, attack enemies or produce food among others.
 
The most important structure is the town center, as if destroyed the match has been lost. It also allows the spawning of villagers, and acts as shelter for them in case of enemy attack. 

If a structure receives enough damage to deplete it's hitpoints, it is destroyed and disappears for the map, as well as the effects it was granting. 

A structure can't be placed too near of another building, regardless of the owner of each one. They can't be built over water, resource pools or troops, neither. 


_Structure specific stats are displayed in the section [[9.4|https://github.com/TinoTano/AoE_Project2/wiki/GDD#94-structures-table-shared]] of this document._

![Imgur](http://i.imgur.com/7pKX2JH.jpg)

_Some structures of the same type but different faction_

### 3.4.1 Building structures

Once a structure have been selected and placed, the required resources will be subtracted from the stores. The building can be abandoned in any point upon here, and it will disappear as it has been destroyed. Spent resources won't be returned, however. 
 
Once a structure has been selected in the UI and placed in the map spending the required resources, a foundation will be placed. It won't be completed and available to use until a villager has finished building it. 

Once a villager has been assigned to a foundation, the villager will move nearby and start working on it. The villager doesn't need to move from the place to finish the structure. The more villagers assigned, the faster the building will be completed. 
 
### 3.5 Upgrades and technologies

Upgrades increase troops and structures stats until the end of the match. This does not only refer to combat-related stats but gathering speed of villagers, cooldowns in military buildings and others. 

The bonus applies to all units or structures of the same type (I.e. Elven Cavalry, Barracks...), not specific units in the battlefield. Effects are granted immediately to both newly and already spawned elements. 

Upgrades can only be researched in the specific related structure and if there are enough resources. The effects granted last the whole match, so they can only be researched once. Some upgrades can only be researched when certain requirements are met. 

Technologies have been grouped inside upgrades section due to similarity, although they have different purposes. Most characteristics are shared with upgrades, with the main difference being that technologies unlock new units and structures instead of improving the current ones.  

### 3.6 Map and terrains 

Maps are territories holding resource pools, town centers and all game elements inside a match. The positions of the elements have been designed specifically to offer balanced victory opportunities to both factions in the match. 

Terrains represent different kinds of soil and apply effects to buildings and units over them depending on the terrain's nature.  


_Terrain effects are displayed in the section [[9.5|https://github.com/TinoTano/AoE_Project2/wiki/GDD#95-terrains-table]] of this document_

![Imgur](http://i.imgur.com/6xC9eLz.png)

_Portion of a desertic map featuring different terrains_
 
# New features 
### 4.1 Campaign map 

The Campaign Map (CM) is a set of regions displayed to the user once he has started a new game. Each region represents an available match with specific settings. Although matches can be played in any order, all of them must be beaten to complete the game. 

Each region is bound to three unique characteristics: map, quest and bonus effects.
  
* **Map** represents the territory where the match will be played. Both general appearance and gameplay elements have been designed to resemble the scenario from LOTR books it is based on. 
* **Quests** are map-related goals delivered to the player at the beginning of the match. Although it isn't necessary to complete the quest to win, doing so will derive in automatic victory. 
* **Bonus effects** are buffs or unlocks granted to player once the respective match has been won.  
* **Difficulty** specifies the challenge level players will face.

Players will start the game already owning the region of Gondor. However, it won't grant any bonus effect. Before every match, it must be chosen which of the currently not controlled regions is  the target. Only if the following match is won, the region will now be controlled and the bonus granted. No matter the result, after the match has concluded players will be transported to CM so a new target can be chosen. 

Only after all remaining regions are under player's control, Mordor region will  be unlocked to be targeted. This region is significantly harder than previous ones, and unlike the others, can only be beaten by completing the related quest.  

![Imgur](http://i.imgur.com/39QXail.jpg)

_Campaign Map at the start of a new game_
 
### 4.1.1 Two faction campaign (not confirmed)

When starting a new game, players are able to choose between two factions: the Free Peoples or Sauron Army. If FP are chosen, the gameplay will follow the guidelines of the previous section. If SA is chosen instead, the initial region will be Mordor and the last one Gondor, and regions Quests will be adapted to fit the new lore. 

_This feature is currently being discussed and could not appear in the final version._ 
 
### 4.2 Heroes 

Heroes are a special type of troop featuring much higher stats and cost than common units. Players start with one available hero, but more can be unlocked by progressing in the campaign.  

Although a player can have more than one hero available for spawning, only one can be active inside a match. This means, if the player wants to summon a different hero than the currently spawned, the previous must be killed. 
 
### 4.2.1 Hero skills (not confirmed)

Heroes have the unique ability of casting skills with a wide range of effects. These skills can be cast without cost, but a cooldown time must be waited between uses. Skills are activated instantly since cast, but can require the player to pick a target. 

_This feature is currently being discussed and could not appear in the final version._

### 4.3 Request alliance

Request alliance is an ability of both player and AI during a match. It's an action with huge resource cost, but provides very significant bonuses. As requesting alliance works differently with each of the factions of the game, below it can be read the details on each one. 
 
### 4.3.1 Free peoples

Free peoples start with wooden structures and troops and technologies with the prefix "Gondor". Paying a high sum of resources, they can call the "Company of the ring expedition", which after completion will unlock the second tier era. This will be fit into the story as signing an alliance with  other human nations.   

Structures will then be made of stone and "Arnor" and "Rohan" prefixed troops and technologies will unlock. If the "Company of the ring expedition" is called again, the third and last tier era will be unlocked, reflected in the story as an alliance with elves and the remaining dwarves.  

In last tier, all Free Peoples units and structures will be unlocked, including the ones prefixed as "elven" and "dwarven". Buildings will have elven aesthetics and most troops will unlock elite versions of themselves.  
  
### 4.3.2 Sauron army

Sauron army faction works in a similar way than Free people's, with few differences:  

* Sauron army structures will not change in appearance after changing era.  
* Some structures will only be unlocked after changing era.  
* The prefixes unlocked will be "uruk-hai" and "haradrim" in second tier, "Great" in third tier. "Great" will refer to big sized troops like Trolls and Balrogs.  
* There are no elite Sauron army troops.  
 
### 4.4 Squads 

Squads are a group of troops assigned to a on-screen UI element allowing quick selection of those units. To assign units, players must select the relevant troops and then one squad icon. The icon will display the number of troops currently assigned and a miniature of the strongest unit in the group (based on cost). 
 
# Storyline 
### 5.1 Game narrative
_Age of the Ring_ has been designed focusing gameplay experience over narrative experience, but some storyline can be found in the game campaign mode. Below it can be seen a fragment of the message delivered to players once they start a campaign. 

_"You are [player name], a Gondor captain with the mission of obtaining the support of neighboring regions to fight against the army raised by the dark Lord. You must travel to the provinces of the Middle Earth, battle against the conquest attempts of Sauron and his minions, and gather reinforcements to attack Mordor and end this war once and for all!"_ 

This will serve as a brief introduction to the CP and the goal of the game. 

# Navigation
### 6.1 Game menus 

In the diagram below it can be seen the gameplay related menus and their connections. 
![Game menus](http://i.imgur.com/LB5gt9Y.jpg) 
 
### 6.2 Starting the game 

Once players have loaded the game in their PC, the main menu tab will appear. If the player selects either "new game" or "load game" he will travel to the Campaign Map tab. Once there, he will choose a match to play and main gameplay will start. If the player chooses instead the "skirmish" option, he will travel to the Skirmish tab.  

### 6.2.1 Setting the match (Skirmish) 
In the Skirmish tab player can toggle: 
* Difficulty 
* Chosen map 
* Max duration of the match (optional) 
* Toggle heavy/light FOW

Once the player has set the specifications as he desires, the button "start" of the tab initializes the match. 
 
### 6.3 Match resolution 

In the Match Summary tab it will be shown statistics and data about a match just won or lost. These statistics include: winner (team), view of the whole map without FOW, number of troops spawned and killed, resource income through time […] 
Once the player has checked all relevant data, he must close this tab to go back to main menu.  

# AI and enemies 
### 7.1 AI flow diagram 

AI will try, in priority order: 

* Defend their base if it's under attack, until the attack is repelled. 
* Defend other controlled buildings if are under attack, until the attack is repelled. 
* Gather resources and create villagers, until a certain amount is stored. 
* Create troops with stored resources, until enough defensive troops have been created. 
* Create troops with stored resources, until enough offensive troops have been created. 
* Send offensive troops around the map to explore, find new resource pools and locate enemy troops and buildings, until * the enemy location is discovered. 
* Send offensive troops to attack enemy buildings. 

When two situations with the same priority appear simultaneously, AI will engage the nearest to it's town center. 

The caps used in decision making (i.e. how many defensive troops are considered enough) will change through the match in base of the time since start, resource abundance and enemy movements. 
 
# User Interface (UI) 
###  8.1 Match UI components
 
When in a match, players will have access to several UI elements, divided in four sections: 
![match UI](http://i.imgur.com/qkX0NMM.png)
 
1. **Top-most tab**

     * On the left, it's displayed the amount of currently stored resources and current and max population.  
     * On the right, a series of buttons that will open the following tabs, from left to right: objectives, technology, chat, diplomacy and menu.  
 
2. **Left bottom tab** 

     * If the selected element is a troop, it will show mostly combat related actions.  
     * If it's a structure, it will show available upgrades and troops to be bought.  
     * If it's a villager, it will show all currently researched structures. 
 
3. **Center bottom tab**

In this tab appears the current state of the selected troop or building. This includes: name, current hitpoints and max hitpoints, […].

If several troops are being selected at once, this tab will display buttons representing each one of them, which can be clicked to select a certain unit. 
 
4. **Right bottom tab** 

The minimap is displayed here, showing the currently explored map region and the elements on it. 
There are as well some buttons with map-related actions. In clockwise order and starting from top-left: xxx, xxx 


# Tables
### 9.1 Legend

![tables legend](http://i.imgur.com/LMNooCc.png)
 
### 9.2 Troops table (Free People)

![FP table](http://i.imgur.com/H1HkGN6.png)

### 9.3 Troops table (Sauron Army)

![SA table](http://i.imgur.com/xbnU9hH.png)

### 9.4 Structures table (shared)

![shared structures](http://i.imgur.com/Ylsbffk.png)

_The time displayed in this table is taken with a single villager working on them. Doubling the number of workers would half construction time._

### 9.5 Terrains table

![terrains](http://i.imgur.com/BGsRSad.png)

_*: from graphics.drs_

[[Back to top|https://github.com/TinoTano/AoE_Project2/wiki/GDD#content-index]]