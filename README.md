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
That sorta works, my main issue is the input system not working similarly to the dialogue system

FIX: Same as Dialogue system

Issue 2: After a long night of experimenting Ismael managed to get a working prototype that works with the controller I made previously! One issue though... the characters retain their position and dont really follow each other.

Fix: After a while, both me and Ismael gave up and I decided to ask Paul when I'm back in Uni.
    Update! Paul has given me a super helpful solution, as my main Issue was not knowing how to reference the position of the player and move the next active object in the array to that position, he showed me a way to reference the remainder of the position of the current active object to the next one in the array length and using that number to set the position to the same as the one that was just turned back on.

    ```
        void ModelSwitch()
    {
        Vector3 position = modelArray[modelNumber].transform.position;
        modelArray[modelNumber].SetActive(false);
        modelNumber = (modelNumber + 1) % modelArray.Length;
        modelArray[modelNumber].SetActive(true);
        modelArray[modelNumber].transform.position = position;
    }

    ```
model switch final fix thank you Paul!


## Component Four - Respawn

While this may be an extremely simple component conceptually, it is used in pretty much every project that involves an obstacle of some sort, so having it on hand as a package I can drop into any project would be super helpful.

I'm starting off by referencing my game project from year 1 again, and what Ive noticed is that the way most respawn mechanics work is not by destroying and recreating any game objects, but by simply teleporting your players position into a specific area, or scene.

However for the intended use of this script I would like it to work in one scene and moving a player to a designated area, rather than resetting the scene or moving us to a different one.

This can be done quite simply by using this short script.

```
using UnityEngine;

public class Respawn : MonoBehaviour
{
    public Transform respawnPoint;

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            Debug.Log("Player has entered the respawn trigger.");
            other.transform.position = respawnPoint.position;
        }
    }
}
```

This script basically just detects when an object with the "Player" tag collides with a the object this script is connected to, and then changes the position of the player object to a specifiied point added through the **respawnPoint** transform.


Problem: No matter what I try the player isnt teleporting, the tag is assigned correctly and so is the respawn point.

Fix: I had the script attached on the player rather than the hazard object... oops
