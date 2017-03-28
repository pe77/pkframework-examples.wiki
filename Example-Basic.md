What's here?
-------
* State Change _(with parameters)_
* Change Background Color

How it works?
-------
```javascript
// Menu.ts

// when press the key...
if (this.spaceBarKey.isDown)
    this.transition.change('Main');  // change to main state (somenthing like game first stage or options state)
```


```javascript
// Main.ts

// when press the key...
if (this.enterKey.isDown)
    this.transition.change('Menu', 1111, 'text', {a:true, b:[1, 2]});  // return with some foo/bar args
//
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

```javascript
// change state bg
this.game.stage.backgroundColor = "#89aca6";
```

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

