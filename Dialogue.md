# Dialogue
## YarnSpinner
YarnSpinner is an extension for Unity made by the people that made Night in the Woods. It is a dynamic dialogue system that lets you create branching dialogue. You can find the documentation of how to write YarnSpinner [here](https://docs.yarnspinner.dev/). We also have a prototyper available to us and the instructions can be found [here](https://github.com/paradroid001/GAD375Prototyper/wiki).
## Dialogue Methods
This section is to discuss how to set up dialogue that are for different methods.
### Collision/Trigger Dialogue
For a Collision or Trigger dialogue, there must first be a collider attached to a GameObject. Set this to be a trigger if that is what is wanted. Add the Object Collider 3D script to the object and the Dialogue(GAD375.Prototyper). In the StartNode section of the Dialogue script, enter the name of the node that you wish for this dialogue to start with. On the Object Collider 3D component, check Collision Tag to "Player". If you are doing a Collision dialogue, then press the + button on the On Enter event, and drag in the Dialogue script. On the "No Function" dropdown, open the Dialogue dropdown and select StartDialogue(). Generally avoid StartDialogue(string). If you are working with a trigger, then you can do the same thing discussed just there but in the OnEnter, OnExit, or OnStay based on how it should work. If you want this to be a one-time dialogue interaction, press the + again on the triggering event, and drag in any component of the object, GameObject > SetActive(bool) and leave the box unticked.
### Interaction Dialogue
For dialogue to be triggered by interaction, the object needs a TIInteractableObject script, and TIDialogue script. First, you will need to add to the interaction. Fill out the details, Interaction Name being what would be presented as the button. Drag the TIDialogue script into the Interaction slot. In the TIDialogue script, drag itself into the On Interaction Start, and TIDialogue > StartDialogue(). Fill out the start node with the entry node that you want this to start at. 
## Dialogue Commands
To create a dialogue command, right above a method, place [YarnCommand("MethodName")]
### Set Character
To set the character portrait display, there are a few methods. 
<<SetCharacter target charName>>
<<SetCharacterEmotion target charName emotionName>>
target would typically be GameManager.
To add a new portrait/character, open the scriptable object Dialogue Portraits and add to the lists. The emotionNames and emotionSprites list should stay the same length at all times.