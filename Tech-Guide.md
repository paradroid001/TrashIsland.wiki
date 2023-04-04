# Tech Guide
This game is to be made in Unity, optimised to work with WebGL and Mobile. While in the testing phase, working with a pc optimisation setup is fine, but the final product should be prepared for at least WebGL.
# Code
## Naming Conventions
### Variables
Variables in scripts should maintain a camel Case format.<br/>
**Ex:**
* Activepoints X
* activepoints X
* activePoints O

### Methods
Methods in scripts should maintain a Pascal Case format.<br/>
**Ex:**
* AmountofTrashPresent() X
* Amountoftrashpresent() X
* amountOfTrashPresent() X
* AmountOfTrashPresent() O

### Scripts
Scripts should be titled accurately, in Pascal Case format. The title should describe the function accurately.<br/>
**Ex:**
* DoThing X
* breakobject X
* Breakobject X
* breakObject X
* doThing X
* BreakObject O
## Coding Syntax
Proper indenting is important for any code that is made for others to read. For example:</br>
if(x < y)</br>
{</br>
(tab) x++;</br>
}