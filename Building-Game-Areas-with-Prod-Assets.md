# Editing Terrain

There is a scene specifically set up for modelling and arranging of terrain and game elements:
```Assets/prod/DemoScene_Milestone_1```

In this scene is the terrain prefab - ```TrashIslandTerrain```

All edits done to this terrain (raise/lower, painting textures, trees, and 'detail' (foliage) will 'stick' to the same prefab as used in other scenes - they change as you edit, you don't need to 'apply changes' (you can't!).

![image](https://github.com/paradroid001/TrashIsland/assets/2684008/d2092586-f716-490e-b0d5-4a98b21f681e)

There are four trees set up in the tree painter, and a number of shrubs/foliage set up in the 'details painter' (both circled) - these are prefabs inside ```prod/Objects/Environment```
* Trees have colliders and navemesh obstacles set up
* Foliage objects don't, because they're not allowed to be collideable.
* Rocks you will have to place manually - terrain tools won't allow you to stack them etc.

_**Note** - when painting trees and especially detail objects, you need the brush settings way down low, or you will just get super-dense fuzz. Obviously this is not useful, but will also completely tank FPS on mobile..._

## Adding other Scene Assets

Prefabs such as buildings, machines, and trash are all available in ```prod/Objects```. Simply drag and place wherever you like - hopefully you shouldn't need to make changes to those prefabs, however here is a primer on how they are constructed:

General Prefab Structure:
All prefabs for placement in scenes are either 
* basic objects (you can't touch or interact with them)
* selectable (you can touch them and get info about them)
* interactable (you can do the above, and additionally interact, e.g. speak, collect, use etc).

![image](https://github.com/paradroid001/TrashIsland/assets/2684008/09afaac8-0eda-4c0c-88f0-cce28e454649)


So each individual prefab (e.g. a piece of trash, or a building) is based on one of these prefab types. The parent object carries this information (the object name, its description, what UI sprite to use, etc) along with other behaviours. The actual model is nested as a child object. If you wanted to replace the model for instance, you just replace the child model object (under the Model gameobject), and apply the prefab change: all instances of that prefab would now use your new model. Any physical colliders should be set up on the model object, not the root (parent) - however trigger colliders may get set up here for interactions. Note that the hidden Capsule object must stay (it is part of the parent object). Also note that the 'renderer' field of the parent object needs to be set to the renderer of the model object: this is so that the model gets highlighted on selection (when touched).

# Testing the Scene

The demo scene has no UI, scene transitions, or anything: it is bare bones. But it does allow the player to run around. This is hooked up via mobile controls: that is, "touches", not "mouse clicks". For that to work, you _must be in simulator mode_ when testing.

![image](https://github.com/paradroid001/TrashIsland/assets/2684008/fe661fdf-149e-4b9b-a8ab-65934a4fbb3d)

 




