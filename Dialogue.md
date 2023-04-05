# Dialogue
## Dialogue asset
To create dialogue assets, you can right click in the project folder and go up to the Dialogue submenu, then select the Dialogue option. The dialogue asset should be kept in the Dialogue folder of the project.<br/>
### Dialogue Array
The Dialogue array is where you can add the lines of dialogue. Each separate element of the array is a separate element of dialogue that will display on its own. Before submitting any dialogue as final, you should ensure that the dialogue fits in the box and if it doesn't, then it needs to be separated into more elements. <br/>
***

### Response Array
The response array contains all possible responses to the final element of one dialogue asset. Through this, you can string together branching conversations. For the purposes of this game, that is not the main function of this that we necessarily want to use. Response Events (later in this document) are the main thing that we will want the responses to use. <br/>
The response text is the words that the game will show the player to select. Ensure that the name will fit into the response box. If it does not, then it will be shown weirdly. The Response Text should be concise. The Dialogue OBJ is the dialogue asset that the specific response will lead to. You can add as many responses as wanted, but limiting it to three at the moment will be visually good since the visuals are not in tact completely and the system still needs some tweaking.<br/>
***

### Character Sprite
The Character Sprite is a 2d sprite that will represent the character. The sprite used should be made in a square ratio and fit to the square closely so that there is not inconsistency between different sprites. For every successive dialogue through a conversation, character sprite should be set again since it will become blank on the next dialogue. Sprites should always be exported as transparent pngs.<br/>
### Character Name
The Character Name is a basic string that is the name of the character speaking. The names should be consistent throughout all conversations, so it is recommended that you should copy and paste between the character's other dialogue assets. If the name is blank then the name will not display, so make sure that the entire tree keeps the same name throughout.
### Dialogue Response And Events
These aspects of the dialogue asset are not used, they are from a previous version of this system. 

***

## Dialogue Activator
A dialogue activator script should be attached to any object that is trying to talk. It should also have a rigidbody and a collider set to trigger that is larger than the object. 
### Dialogue OBJ
Dialogue OBJ is the dialogue asset that is the start of the conversation that the activator will cause. Always make sure that it is the first. <br/>

***

### Dialogue Response
The second variable on the object. This is a separate component on the object that will create events on the responses. If the dialogue does not have any responses that will cause an event, then this variable can be left empty. 

***

### Dialogue UI
This variable is a component on the UI. It links the object to the UI. 

***

### Char Sprite, Char Name, Has E
These variables are remnants of past projects this would work on. 

***

## Dialogue Response Events
If a dialogue has events that will happen based on them, then add the Dialogue Response Events script. This script can be added multiple times to line up with multiple dialogue assets.
### Dialogue OBJ
The dialogue asset to which the script refers. It will read the amount of responses that this has assigned to it. 

***

### Events Array
The events array will automatically update to the amount of responses to the dialogue obj. The OnPickedResponse is a list of all the different events that will be caused. 

***

## Dialogue UI
This script goes on the UI of the scene. It manages the UI section of the UI.
### Dialogue Box
This is the overarching GameObject for the Dialogue box. 

***

### Text Label
This is the text element of the UI where the dialogue will be displayed. 

***

### Char Sprite
This is the Image in the UI that the Character's sprite will display in. 

***

### Char Name
This is the text element of the UI where the character's name will be displayed. 

***

## Type Writer Effect
This script goes on the UI, and determines the speed at which the text will be typed. 

***

## Response Handler
This is used to display responses to dialogue.
### Response Box
This is the GameObject that is above the responses. 

***

### Response Button Template
This is a prefab of a template that creates two different options. 

***

### Response Container
This is the spot from which the responses will originate. 