# University Experience 

## Character Animation
Within my university course, I have learned a variety of techniques to animate characters from 2D to 3D such as movement animations within 3DS Max, animating within unity using animation events to perform specific user-created functions to apply certain actions based on the time of the animation which is perfect for fast-paced attacks since the damage of an attack will be applied precisely at the correct point. Also, I have learned how to key-frame face rigging a character for dialogue within games. Most of these skills have been developed using 3DS Max. 

Specific animation principles that I have implemented into my own animations to use within my development:
* CAT Rigging - This involved skinning the character to a rigging mechanism within 3DS Max to allow the character to be animated by moving the bones of the CAT rig, this also involved a lot of fine-tuning to skin the character correctly and ensure that there were no major weighting issues within the final animations.
* Face Rigging - Face Rig development taught me how to create a different facial expression and animation for each sound within the dialogue. In my animation unit, it required me to create 12 different facial animations in order for the dialogue to perform realistically and key-frame each animation at the precise point of each specific word.


## AI Techniques/Coding Techniques
I have developed and implemented multiple AI techniques within all of my projects to produce a realistic and challenging experience for all players depending on the difficulty using behaviour trees, Hierarchical Task Networks(HTN), Goal-Oriented Action Planning (GOAP) and State Machines to control the behaviour of the AI within my games. I have coded and scripted all of these techniques within Unity using C#

These AI techniques are very useful to develop realistic AI behaviour, for example, I have used state machines to control each action of the AI within the game based on the conditions within the environment such as dodging/blocking if the player is about to attack or performing a counter-attack. Each state is transitioned to depending on the player's actions towards each specific AI since bosses and more advanced enemies will have more complex state machines. State machines are perfect for reactive and fast-paced AI systems.

[State machine scripts developed for my personal project](https://github.com/Jamman65/Game-Dev-Portfolio/tree/main/Personal%20project%202/Assets/Scripts/States)





## Example of GOAP System

Below is an example of a Goal Orientated Action Protocol system that I have successfully implemented within my own project, where the AI is instructed to  complete a list of actions within a GOAP plan such as:

* Finding and equipping a sword and shield within the scene
* Traversing through the environment to find the player with the use of Navmesh
* Performing a dodge action when the player attacks the AI
* If the player performs a heavy attack then the AI will block the attack using its Shield
* Once the AI finds an opening where the player is not attacking then the AI will perform an attack and inflict damage towards the player
* After all the actions have been completed the GOAP Plan will finish.



GOAP is best suited to instruct an AI to reach a specific goal by completing actions in the order of priority set out by the developer to reach the final goal by completing all the predefined actions.

[GOAP Scripts](https://github.com/Jamman65/Game-Dev-Portfolio/tree/main/Personal%20project%202/Assets/GOAP%20Scripts/GOAP)


![goap](https://user-images.githubusercontent.com/71873396/231200958-e520e87e-bb38-457a-8ffa-03b3173cfc17.png)



![goap2 (2)](https://user-images.githubusercontent.com/71873396/231202166-7628662c-92f0-48cb-8ad9-d59eddae4ae2.png)


![goap2](https://user-images.githubusercontent.com/71873396/231202236-57576503-f9c2-4a25-9fab-acdad2d4d81b.png)

![goap4](https://user-images.githubusercontent.com/71873396/231202294-0ccd1c06-750c-42f1-ab9a-2b96f3cbcc39.png)

![Screenshot_19](https://user-images.githubusercontent.com/71873396/231443439-c1231337-3073-4c55-b1dc-bc88ac573b6e.png)


![Screenshot_20](https://user-images.githubusercontent.com/71873396/231443621-64d410d3-841a-44df-a8de-e93a763e0472.png)

![Screenshot_21](https://user-images.githubusercontent.com/71873396/231443643-29407306-09df-40d0-81c0-3edcac8aa677.png)


## Game Engine Development (OpenGL & LUA)
I have designed and developed my own game engine over my university course which was created using OpenGL and LUA scripts. All of the scripts and components for the game engine have been created from scratch such as functions that allow individual game objects to be created by the developer which is rendered within the scene, developers can utilise the game engine to create their own game objects with transforms, scripts, rigidbody, materials, physics and shaders. New users can add to the level script of the project to add individual objects into the scene with scripts attached, these scripts are controlled by LUA which allows the user to utilise all of the LUA libraries to create their own custom scripts that can add functionality to the game objects within the scene such as adding movement, rotation, AI, etc.



Below is a screenshot showing individual game objects being rendered within the game engine utilising colliders, materials, shaders, rigidbodys and physics. LUA scripts are also utilised to allow the character to move around the scene as well as using a custom input manager script. 

![image](https://github.com/Jamman65/Game-Dev-Portfolio/assets/71873396/f6e8728c-76cd-4069-a633-72bd0794829d)




