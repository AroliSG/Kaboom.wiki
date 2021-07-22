## obj.action
#### runs every frame when obj exists.
```js 
obj.action (function () {
    /*
         entity 
         game
         mousePos 
         mouseIsEnabled
         screenSize
         Key (key, callback)
    */

    Key ("up", function () {
        if (event == "down") entity.move2d (0, -5); 
    });
 
    Key ("down", function () {
        if (event == "down") entity.move2d (0, 5); 
    });

    Key ("right", function () {
        if (event == "down") entity.move2d (5, 0); 
    });

    Key ("left", function () {
        if (event == "down") entity.move2d (-5, 0); 
    });
    
    Key ("space", function () { 
        if (event == "up") entity.Jump (150);  
    });    
});
```

## obj.exists & obj.Is
#### check if obj exists & if obj has certain tag (s). Only available inside event obj.collides 
```js
obj.collides ("bumpFoot", function (obj) {
    if (obj.Is ("enemy") && obj.exists ()) 
       Console.Print ("Working!");
    }
}); 
```

## obj.remove ();
#### remove the game obj specified from canvas.
```js
obj.collides ("bumpBody", function (obj) {
    if (obj.Is ("enemy") && obj.exists ()) {                                              
        obj.remove ();  
        Console.Print ("obj enemy was removed from canvas.");     
    }
}); 
```