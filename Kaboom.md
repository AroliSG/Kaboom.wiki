## getTag
#### get an array of objects with a certain tag
```
Console.Print (Kaboom.getTag ("enemy"));
```

## scene
#### describe a scene, and leads to your new 2d adventure!
```
Kaboom.scene ("sceneTag", funtion () {
   // Your code
});
```

## start
#### start your first scene
```
Kaboom.start ("sceneTag");
```

## go
#### switch among scenes
```
Kaboom.go ("sceneTag", ... );
```

## destroyScene
#### destroy a specific scene
```
Kaboom.destroyScene ("sceneTag");
```