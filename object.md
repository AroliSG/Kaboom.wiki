# obj.action
#### runs every frame when obj exists.
``` 
obj.action (function () {
    Key ("right", function () {
        if (event == "down") 
            entity.move2d (5); 
    });
 
    Key ("left", function () {
        if (event == "down") 
            entity.move2d (-5); 
    });
    
    Key ("space", function () { 
        if (event == "up") 
            entity.Jump (150);  
    });    
});
```

# 