# learning-journal-YR2
my programming journal for year 2 of uni

## Component One - 2.5D Player Controller

For my project I really want to experiment with 2D Sprites in a 3D environment, so I decided to start with the basics of this concept, and just make a traditional character controller and seeing what happens when I put it in a 3D World. 
It took me a while to figure out how to use sprites in 3D so I expanded on this by following a tutorial by 'That Unity Dev' that I found on [gamedev.tv] (https://gamedev.tv/courses/unity-2-5d-turn-based-combat) so it went quite smoothly after the fact in terms of the basic framework of the code and getting a sprite to function properly in a 3D world, this includes integrating animations and making sure the sprite faces the right way when you move it.

My first problem has appeared when trying to port the package into a new project, the script doesn't recognize the input system on the new project for some reason

FIX: Must Press ==Generate C# Class== on the input system inspector

## Component Two - Dialogue System

This is an essential to all of my projects, I like to focus on writing and narrative in a lot of my games so some sort of dialogue system is always going to be present. One of my favorite dialogue scripts one I used in my first year games specialism project so I imported that into a new project.

While trying to make this script work with my previous character controller, I ran into my first issue, the inputs I'm using on this (Legacy - In code) are clashing with the new input system I used for the player controller, so I need to work on upgrading those.

FIX: While working with my friend Ismael, on the character swap component, we found a solution that works for an issue we had for both that and this component! As we were struggling to modernize the inputs on that one as well, this [YouTube video] (https://youtu.be/wXvwgdvvS9I?si=YYgGGyZxOdHjSuH5) (he found solved our exact issue which was a super quick formatting change)#

## Component Three - Character Swapper

This will be my most ambitious script that I hope will work as intended as it's an idea Ive been experimenting with for a while and thought this would be the perfect time to try it!
Starting off I am experimenting with an Array based system that I can put multiple objects in to and have a button to cycle in between them.
```
modelArray[modelNumber].SetActive(true);
modelArray[modelNumber].SetActive(false);
```
