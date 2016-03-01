# StartMenu scene
## Globals object
Defines the ControlScheme enum and is never destroyed.  Persists between scenes in order to save initial setup variables such as which control scheme is being used.
## StartMenuButtons script
Gets a reference for the Globals object.   Uses only one other function, SetControlScheme().
### SetControlScheme(int schemeNum)
This script sets the controlScheme on the Globals object based on the input parameter and loads the next scene.  This script is on each button on the scene.  It is called when that button is pressed and passes an int into this function based on the button that was pressed.   You can see this and change what value is passed in that button's OnClick() event in the Inspector. 