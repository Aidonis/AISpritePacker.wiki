# Initial Launch
Launch the AISpritePacker.exe

# Initial Settings
The app should start with the following default values:
* Canvas Width: 512
* Canvas Height: 512
* Margin: 10

### Notes:
* Changing the values of the canvas width/height should modify the canvas visual when the text box loses focus.
* Margin refers to the distance between the next sprite placed and its right neighbor

# Importing Sprites
## Option A:
	1. Select File -> Import
	2. Browse to your sprites
	3. Select the sprites you wish to import
	4. Select Open

## Option B:
	1. Browse to your sprites from the windows explorer
	2. Drag and drop the sprites to the canvas

# Exporting Spritesheets
## Option A:
	1. Select File -> Export
	2. Select a folder to save to

## Option B:
	1. Push the Export Button!
	2. Select a folder to save to

### Notes:
* Exporting will output a ".png" and ".xml" to the folder you selected

Example:	
* spriteSheet1.png
* spriteSheet1.xml

# XML Breakdown
XML will be exported in the following format:

## Root Node: Atlas

| Attributes    | Definition    |
| ------------- | ------------- |
| Width         | Width of the Sprite Sheet |
| Height        | Height of the Sprite Sheet      |
| Sheet         | File path to the Sprite Sheet      |


### Notes:
* Filepath may need to be changed depending on your project. Defaults to the output folder.

## Child Node: Sprite

| Attributes    | Definition    |
| ------------- | ------------- |
| x0         | Refers to the Y position of the sprite |
| y0        | Refers to the Y position of the sprite  |
| Width         | The width of the sprite      |
| Height | The height of the sprite |

### Notes:
* The (x,y) coordinate refers to the top-left of the sprite

# Exiting
When you've completed your sprite packing you may exit the app by:
* Selecting File -> Exit

or
* Closing from the top-right red X