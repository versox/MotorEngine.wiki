## **Planning Your Game**
Planning is a very crucial part of game development. The aim of this tutorial is to help you plan your game, so that it works well with MotorEngine™. Below, we will go through the different parts of Motor Engine that you can use for your game and how they can help you.

## **Scenes:**
A scene acts as a location or set for your game. Think of your game as a play, different parts of the play have different props involved with them and throughout the play the scenes end up switching. In game development scenes can represent different levels or menus. Think of the different scenes your game might have and the objects associated with each scene, plan them out on a piece of paper. How will the player switch between these scenes?

## **Sprites:**
Games require graphics! Sprites act as placeholders for these graphics and will be used later on to create your game objects. MotorEngine™ allows you to load png and bmp images into your game, giving you the ultimate graphical experience. It is a good idea to plan out all the sprites you will need in order to create your game. Everything from background images, to random objects, to your main player sprite. Remember! You may need a few different sprites for the same object if you plan to make it move. We suggest that you create your sprites in a compatible format and keep them moderately sized (in terms of pixel size) as this will give you the best results!!
- Background: 500 - 2000 pixels (width/height)
- Character: 200 - 1000 pixels (width/height)
- Random objects: 200 -1000 pixels (width/height)

Remember that these are just guidelines! MotorEngine™ supports sprite scaling so it won't be impossible to fix weird sizing later on.

## **Objects:**
Objects are most of what can be interacted with. Objects make many things, objects can be the ground that your character walks on, an enemy that your character must defeat, obstacles and traps to cause problems for the characters, to the character itself!
The objects all share some things, every object has a "hit box" (The space which the object occupies), this hit box consists of two numbers, the width and the height. Every object will have these features, but fear not brave coder: this will not limit your game in any way. You can still give some objects that you choose a virtual life, you can give them movement, and textures.
Remember: In order for any interactions, you will need an object and an event to handle this.
What is an event you ask? Well it is an...


## **Events:**
An event is something that happens, it can be based off of the player clicking a button or hitting a key, or a random number being selected by the computer.
An event is the trigger for the computer to do something, you should think about what events you will need; if you want something to happen when you press a key, you will need a Key-event (and to register a key); if you want something to happen when two hit boxes collide, you will need a different kind of event.
If you have an idea for something that you want, but don't know how to do it, call Carson just by shouting his name until he hears it. Don't worry, he will eventually*.

*he might not.

