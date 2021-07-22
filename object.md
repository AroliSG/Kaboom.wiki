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

## collides;
#### check when an obj collides with your 'player or entity'.
```js
obj.collides ([entryList](https://github.com/AroliSG/Kaboom/wiki#objcollides-entry-list), function () {   
     // check is entity 'hit' was an enemy, we can determine this when adding an alias to your entity.
    /*
        entity
        game
        hit.Is
        hit.entity

           // This will call the element above the 'hit entity'. Check the mario sample script for more understanding of this function.
        hit.spawn ({repeats = 5}) or hit.spawn ();

          
    */
    if (hit.Is ("enemy") {                                   
       hit.entity.destroy2d ();
    }   
}); 
```