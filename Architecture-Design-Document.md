# Architecture Design Document
### Top Down Shooter

## Purpose of Document
The purpose of this document is to provide an insight into the architecture of the Top Down Shooter project. We will briefly discuss implementation as well as difficult problems we foresee happening in each team.

## Purpose of Product
The purpose of this project is to not only create a small, fun top down shooter game, but also to learn how game engine technologies work and how best to utilize them in a team setting.

## Overall System Architecture
The game engine we have chosen to use is the Unity engine. The game will be built with Unity’s built in code libraries and assets along with some custom imported assets. The built in libraries provide additional function to each object built in Unity including physics, collision, drawing and other transformations. This reduces the amount of code necessary as the scaffolding is already in place.

The game’s UI ultimately consists of and is controlled by our assets. We will have multiple types of assets in our game including materials, models, prefabs, scenes, scripts, and audio. 

The core component of a game in Unity are scenes. The scenes consist of the space the game is played in, with all the objects and assets loaded into it. Each object is controlled by a script. There will be scripts to control the camera, player, enemies and their spawns, level interaction, etc. Within each scene, an individual level and a copy of the player character are added. Some scenes will consist of UI elements alone for menu navigation. The game is made up of a combination of these scenes.

The scripts we write will be what ultimately controls everything that happens in the game. There will be a script to control menu navigation to start the game. Once the game has started, there will be scripts to control the camera, player (and player’s movement/abilities), weapons (and bullets), enemies, and spawns.

The rest of the assets are objects that are controlled by the scripts. That includes the “physical” in-game objects as well as the music and sound effects. The physical objects will have collision detection that can be accessed in the scripts for determining when an enemy was shot or the main character should take damage.

## Team Divisions/Approach
Our team organization is as follows: a chief architect, a project manager, a character team, and a level team. The chief architect will create the core functionality as well as providing instruction and assistance to teams as needed. The project manager will provide organization, keeping the team on track, and provide assistance to teams as needed. The character team is in charge of creating a main character asset, enemy assets, weapon assets, and writing the corresponding scripts. The level team is in charge of the flow of the game. This includes menu navigation, entering, and exiting the game mode. They will be creating the first level and maybe more if time allows.

## Hard Problems
Many of the challenges we will face in this project revolve around us trying new things that we haven’t done before. Everyone as a team is in the process of learning how to use Unity in general. On top of that, each team is anticipating the following difficulties:

Character team challenges:
* Creating enemies that present a challenge to the player
* Correctly using collision detection
* Character animations
* Transitioning player from the main character to a tank and back

Level team challenges:
* Having smooth character/obstacle interaction
* Obstacle variety

## Architecture Document
![Architecture Document](https://github.com/bmarker6/cs428-top-down-shooter/blob/master/TopDownShooter/Architecture%20Design.jpg?raw=true)