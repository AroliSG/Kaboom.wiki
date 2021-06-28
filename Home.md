### Welcome to the kaboom.nut wiki

> Kaboom Events
  - addLevel
  - addEntity
  - getTag

> Player Events
  - .collides (event, callback);
  - .move2d (Number Speed X);
  - .Jump (Number Speed Y)
  - .action (callback (component));
     - `component.createKey (key, callback)`

> Player.collides Event
  - bumpLeft 
    - `non-player`
  - bumpRight 
    - `non-player`
  - bumpBody
    - `non-player` 
  - bumpHead
  - bumpFoot - If hit ground

> non-player has only 3 collision events, they were specified above. Also applies for getBumpHeading Event.
> collision and gravity are automatic assigned to non-player and player.


# `Usage`

```
   local c = UI.Kaboom ({
       id = "myfirst2dgame"
       Size = VectorScreen (700,500)
       loadRoot = "kaboom/blocks/"
   });

- loadRoot (string) - Load the sub-roots
- plugins (array) - add a custom event
```

