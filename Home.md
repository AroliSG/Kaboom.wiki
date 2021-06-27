### Welcome to the kaboom.nut wiki

> Kaboom Events
  - addLevel
  - addEntity

> Player Events
  - .on (event, callback);
  - .move2d (Number Speed X);
  - .Jump (Number Speed Y)
  - .action (callback (component));
     - `component.createKey (key, callback)`

> Player.on Events
  - IsGrounded (); - If is on ground
  - IsJumping (); - If is jumping.
  - IsMoving (); - If is moving
  - IsBumped (); - If bumped any obj. 

> Player.on Event Collision.
  - bumpLeft 
    - `non-player`
  - bumpRight 
    - `non-player`
  - bumpBody0 
    - `non-player`
  - bumpHead
  - bumpFoot - If hit ground

> non-player has only 3 collision events, they were specified above. Also apply for IsBumped Event.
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

