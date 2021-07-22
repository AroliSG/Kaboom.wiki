# Welcome to the Kaboom Github
#### kaboom uses tags to group objects and describe their behaviors.

> Kaboom Events
  - addLevel
  - addEntity
  - getTag
  - getPos
  - getParent
  - getDistance
  - render
  - Timeout
  - every
  - camShake

# obj
##### Functions
  - .move2d (X Integer, Y Integer);
  - .Jump (Integer);
  - .destroy2d ();
  - .props ();
  - .render ();
  - .playAnim (Id, {Optional array});
  - .collect ();
  - .collides (Entry, callback) 


##### Events
  - .collides (event, callback);
  - .action (callback);
     - Key (event, callback)
     - context
     - entity

### obj.collides Entry List
> gravity game.
 - bumpFoot
 - bumpHead
> no-gravity game.
 - bumpTop
 - bumpBottom
> both
 - bumpLeft
 - bumpRight 
 - bumpBody
 - bumpSides
 - obj Alias, Like bumpBody but will only loop the specified obj.

### obj.props ()
> Booleans
 - .getIsJumpingStatus ();
 - .getIsMovingStatus  ();
 - .getIsScaledStatus ();
 - .getIsFallingStatus ();
 - .getIsGroundedStatus ();
 - .getIsExists ();
 - .getIsOutOfWorld ();
    
> Receiving data
 - .getBumpHeading ();
 - .getHeading ();
 - .getDistance (Entity).radius (Number) or .getDistance (Entity).dist;

> Editing data
 - .spin (Integer);
 - .Scale (Integer) or .Scale (X Integer, Y Integer);

#### Usage

```js
local K = UI.Kaboom ({
    id = "myfirst2dgame"
    loadRoot = "kaboom/blocks/"
});

- loadRoot (string) - Load the sub-roots
- plugins (array) - add custom events
- 
```

