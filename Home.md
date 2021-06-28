# Welcome to the kaboom.nut wiki

> Kaboom Events
  - addLevel
  - addEntity
  - getTag

# Entities
##### Functions
  - .move2d (Integer);
  - .Jump (Integer);
  - .Scale (Integer);
  - .remove ();

##### Events

  - .collides (event, callback);
  - .action (callback);
     - Key (event, callback)
     - context
     - entity


### Entity.collides Entry List
 - bumpLeft
 - bumpRight 
 - bumpBody
 - bumpHead
 - bumpFoot

### Entity.props Event
 - .getIsJumpingStatus ();
 - .getIsMovingStatus  ();
 - .getIsDestroyedStatus ();
 - .getIsFallingStatus ();
 - .getIsGroundedStatus ();
    
 - .getBumpHeading ();
 - .getHeading ();
 - .getScale ();
 - .getDistance (Entity);


#### Usage

```
local K = UI.Kaboom ({
    id = "myfirst2dgame"
    Size = VectorScreen (700,500)
    loadRoot = "kaboom/blocks/"
});

- loadRoot (string) - Load the sub-roots
- plugins (array) - add custom events
```

