What's here?
-------
* Create Custom Element__(char)__ Class
* Layers System
* Load/Move Sprite

How it works?
-------

Create __[anything].ts__ in any folder. _// Simon.ts here_

Load framework:

```javascript
/// <reference path='../../../vendor/pkframework/ts/pkframework.d.ts' />
```

Extend __Pk.Element__:
```javascript
// chars/Simon.ts

export class Simon extends Pk.PkElement {
```
>__Pk.Element__??? Imagine a box. The box can contain multiple images, animations, functions, position, size...
>You can extend this class to most things that have some logic

Everything inside Simon.ts, contains the game logic. How the character should work, interactions, image, animation... 
It is a small class, and all lines are commented. Take a look!

You can capture keyboard:
```javascript
this.cursors = this.game.input.keyboard.createCursorKeys();
```
and use:
```javascript
this.cursors = this.game.input.keyboard.createCursorKeys();
```

The __update__ function inside a state runs every loop, per frame.
In this part it is checked whether the button is pressed.

```javascript
// Main.ts

update()
{
	// pressbutton is pressed
	if (this.cursors.left.isDown)
		this.simon.move(GameBase.SimonDirection.LEFT);
	//
```



```javascript
// Main.ts

// when press the key...
if (this.enterKey.isDown)
    this.transition.change('Menu', 1111, 'text', {a:true, b:[1, 2]});  // return with some foo/bar args
//
```

### Layers System

Ok, ok. Look:

![](https://camo.githubusercontent.com/d8d1b46a99804ca05ea4ceed47507e7ed49a1aa1/687474703a2f2f692e696d6775722e636f6d2f476e375639464a2e706e67)

First, you add the layers. At this point, the order in which you create them, sets the order.
```javascript
// Main.ts

// add layers
this.addLayer('stage-back');
this.addLayer('player');
this.addLayer('stage-front');
```
>The [addLayer] method is part of Pk.State.

Here, you add an element in the layer:
```javascript
// Main.ts

this.addToLayer('player', this.simon);
```

### Load/Move Sprite

__sprite sheet__
```javascript
// Load.ts

// default
this.load.spritesheet('simon', 'assets/default/images/player.png', 58, 96, 5);
```
__Image__

![](http://i.imgur.com/QeN5sJx.png)

Dimension:290x96. 290/5(frames) = 58.

Got it? If you do not understand, I give up.

The first argument is the asset identification key. ```'simon'```

To load the other shits:

```javascript
// Load.ts

// state level 1
this.load.image('level1-bg', 'assets/states/level1/images/bg.png');
this.load.audio('level1-sound', 'assets/states/level1/sounds/sound-test.mp3');
```
> The Pk Framework core works using the Phaser.io. So, all Phaser examples work here. [Phaser.io Examples](https://phaser.io/examples/v2/category/loader)


Screens
-------

![](https://camo.githubusercontent.com/3d7f030cdfd35e2d70f3f064c49cd6547542f819/687474703a2f2f692e696d6775722e636f6d2f5379766a3245672e706e67)

*(hey kiddo you want get some drugs?)*

__Run this model__

```bin
$ pkframe init -p layers
```

[\>\>Parallax](https://github.com/pe77/pkframework-examples/wiki/Example-Parallax)