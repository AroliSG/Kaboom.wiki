### Welcome to the kaboom.nut wiki

> Kaboom Events
  - addLevel
  - addEntity

> Player Events
  - .on (event, callback);
  - .move2d (Number Speed X);
  - .Jump (Number Speed Y)
  - .action (callback (onKey));
     - `onKey.createKey (key, callback)`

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


