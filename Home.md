# Welcome to the Kaboom Github
#### kaboom uses tags to group objects and describe their behaviors, functions below all excepts 'render, getPos', accepts the 'tag' as first arguments, following a callback.

> Kaboom Events
  - addLevel
  - addEntity
  - getTag
  - getPos
  - render

# obj
##### Functions
  - .move2d (Integer);
  - .Jump (Integer);
  - .Scale (Integer);
  - .remove ();
  - .props ();

##### Events
  - .collides (event, callback);
  - .action (callback);
     - Key (event, callback)
     - context
     - entity

### obj.collides Entry List
 - bumpLeft
 - bumpRight 
 - bumpBody
 - bumpHead
 - bumpFoot
 - bumpSides
 - Alias [will loop only objects with the specified alias]

```
obj.collides ("enemy", function (obj) {
});
```

### obj.props Function
> booleans
 - .getIsJumpingStatus ();
 - .getIsMovingStatus  ();
 - .getIsDestroyedStatus ();
 - .getIsFallingStatus ();
 - .getIsGroundedStatus ();
    
> results
 - .getBumpHeading ();
 - .getHeading ();
 - .getScale ();
 - .getDistance (Entity);


#### Usage

```js
local K = UI.Kaboom ({
    id = "myfirst2dgame"
    Size = VectorScreen (700,500)
    loadRoot = "kaboom/blocks/"
});

- loadRoot (string) - Load the sub-roots
- plugins (array) - add custom events
- 
```

