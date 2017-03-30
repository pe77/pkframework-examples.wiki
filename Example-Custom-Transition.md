What's here?
-------
* Custom Animated Transition

How it works?
-------

### Custom Class

Create __[anything].ts__ in any folder. `// CustomTransition.ts here`

Extends `Pk.I.TransitionAnimation`interface.
```javascript
// CustomTransition.ts

module GameBase
{
    export module CustomTransition
    {
        export class Alpha implements Pk.I.TransitionAnimation {
```

__You need:__

`event:PkEvent` *// to warn when finished animation*

`start();` *// when the old state exit begins*

`end();` *// when the new state entry begins*


Thus, in this example we have:

```javascript
start()
{ 
    // create a full screen black retangle alpha 0
    this.retangle = Pk.PkUtils.createSquare(this.game, this.game.camera.width, this.game.camera.height, "#000000")
    this.retangle.alpha = 0;

    // create a tween animation
    // tween samples: http://phaser.io/examples/v2/category/tweens
    var t = this.game.add.tween(this.retangle).to( { alpha: 1 }, this.changeTime, "Linear");
    t.onComplete.add(()=>{

        // dispatch end transition | mandatory
        this.event.dispatch(Pk.E.OnTransitionEndStart); 
    }, this);
    t.start(); // play tween
}

end()
{
    // create a full screen black retangle alpha 1. Revert previous transition
    var retangle = Pk.PkUtils.createSquare(this.game, this.game.camera.width, this.game.camera.height, "#000000")

    // create a tween animation
    // tween samples: http://phaser.io/examples/v2/category/tweens
    var t = this.game.add.tween(retangle).to( { alpha: 0 }, this.changeTime, "Linear");
    t.onComplete.add(()=>{
        // dispatch end transition | mandatory
        this.event.dispatch(Pk.E.OnTransitionEndEnd); 
    }, this);
    t.start(); // play tween
}
```

The methods have to be fired to warn when the animations are finished:

```javascript
this.event.dispatch(Pk.E.OnTransitionEndStart); 
// and
this.event.dispatch(Pk.E.OnTransitionEndEnd); 
```

### Using/Call your custom transition

```javascript
// Main.ts and Menu.ts

// create a custom transition effect
// states/transitions/CustomTransition.ts
this.transition.transitionAnimation = new GameBase.CustomTransition.Alpha(this.game);
```



Screens
-------

![](http://i.imgur.com/Nmo9gWI.png)

__Run this model__
```bin
$ pkframe init -p transition
```