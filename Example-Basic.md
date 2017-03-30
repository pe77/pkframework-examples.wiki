What's here?
-------
* State Change _(with parameters)_
* Load Assets

How it works?
-------
```javascript
// Menu.ts

// when press the key...
this.spaceBarKey.onDown.add(()=>{
    this.transition.change('Main'); // change to state Main
}, this);
```


```javascript
// Main.ts

// when press the key...
this.enterKey.onDown.add(()=>{
    this.transition.change('Menu', 1111, 'text', {a:true, b:[1, 2]});  // return with some foo/bar args
}, this);
```

You can get these parameters *here*
> Open your browser console log
```javascript
// Menu.ts

init(param1, param2, param3) // or | init(...args:any[]) 
{
    super.init(); // if whant override init, you need this line!
    console.log('params:', param1, param2, param3);
}
//
```

### Load Assets

As it is a basic demonstration, I will not give me a detailed explanation for now (follow the other examples).

Here is a file, Loader.ts, which extends from Pk.PkLoader.

In the preload method, after super.preload, you put the things you will need for your game.

```javascript
Load.ts

// default
this.load.spritesheet('simon', 'assets/default/images/player.png', 58, 96, 5);

// state level 1
this.load.image('level1-bg', 'assets/states/level1/images/bg.png');
this.load.audio('level1-sound', 'assets/states/level1/sounds/sound-test.mp3');

// state main
this.load.image('titlepage', 'assets/states/main/images/titlepage.jpg');

// state loader
this.load.image('loadingbar', 'assets/states/loader/images/loader.png');
this.load.image('logo', 'assets/states/loader/images/logo.png');
```
> The Pk Framework core works using the Phaser.io. So, all Phaser examples work here. [Phaser.io Examples](https://phaser.io/examples/v2/category/loader) *If you want to know what can be loaded here, see these other examples.*

In the next few examples, I'll demonstrate how to create a custom load screen.

Screens
-------

__Menu__

![](http://i.imgur.com/aqMuT8d.png)

__Main__

![](http://i.imgur.com/ZWF2OcX.png)

__Run this model__

```bin
$ pkframe init -p basic
```

[\>\>Layers](https://github.com/pe77/pkframework-examples/wiki/Example-Layers)
