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

## obj.collides
#### check when an obj collides with your 'player or entity'.
```js
obj.collides (entryList, function () {   
    /*
        entity
        game
        hit.Is
        hit.entity

           // This will call the element above the 'hit entity'. Check the mario sample script for more understanding of this function.
        hit.spawn ({repeats = 5}) or hit.spawn ();
    */

    // check is entity 'hit' whether or not an enemy, we can determine this when adding an alias to your entity.
    if (hit.Is ("enemy") {                                   
       hit.entity.destroy2d ();
    }   
}); 
```
[entryList](https://github.com/AroliSG/Kaboom/wiki#objcollides-entry-list), [MarioScript](https://github.com/AroliSG/Kaboom/blob/main/Examples/mario.nut)

## obj.playAnim
#### bring your game to life with anims. You can use single Id or multiples Id.
```js
obj.playAnim([Id]);

  // play around with this 'entries'.
obj.playAnim([Id, ...], {
    flip        = true
    mirror      = true
    rotate      = "up" or "down"
    animSpeed   = 0.5
    Immobilized = 0 
});

```

## obj.collect 
#### use the collection to save data inside an entity.
```js
// store value by beginning the class
obj.collect ([ [1,"hola"], [2,0] ]);
// and access it normally by Key
obj.collect ().get (1);

// returns the current element count.
obj.collect ().size ();

// returns true if the key exists, false otherwise.
obj.collect ().has (Key);

// stores the value by the key.
obj.collect ().set (Key, Value);

// returns the value by the key. null if key doesn’t exist in collection.
obj.collect ().get (Key);

// removes the value by the key.
obj.collect ().remove (Key);

// removes everything from the map.
obj.collect ().clear ();

// loop all Keys and their values
obj.collect ().forEach (function (Key, data) {
});
```

**Important:** for using action you need to place obj.render (), Inside the render function (); 

