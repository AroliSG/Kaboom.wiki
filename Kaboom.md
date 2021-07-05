## getTag
#### get an array of objects with a certain tag
```js
Console.Print (Kaboom.getTag ("enemy"));
```

## scene
#### describe a scene, and leads to your new 2d adventure!
##### Scenes are the different stages of a game, like different levels, menu screen, and start screen etc. Everything belongs to a scene
```js
scene("level1", () => {
});

scene("level2", () => {
});

scene("gameover", () => {
});
```

## start
#### start your first scene
```js
start ("sceneTag");
```

## go
#### switch among scenes
```js
go ("sceneTag", ... );
```

## destroyScene
#### destroy a specific scene
```js
destroyScene ("sceneTag");
```

## render
#### updates every frames until scene got destroyed.
```js
render (funtion () {
});
```