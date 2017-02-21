This section explains how you can create your own categories to separate games and other subcategories.    
The github includes _nodes_struct.csv_ and _gamedb.csv_ for you to follow the general format.

# node_struct.csv    

_node_struct.csv_ Restrictions:    
1) All ID must be unique, no duplicates. Try to use smaller ID first to avoid collision with steamgame IDs    
2) Name column must not have a duplicate. If you are reusing the same word or phrase, try to prefix/append a character or number    

_node_struct.csv_ Column definitions:    
**ID**: Unique identifier for a category    
**parent_ID**: The parent category or node that a subcategory resides. If it is a first level category (under the start button), then a "\N" should be placed here    
**Name**: Category Name    
**Last_Node**: (Unused atm), signifies if a node is the last node or not. 0 for False, 1 for True

## Creating Categories (Orange Nodes)    

**Creating 1st Level categories (Categories that appear after pressing Start):**    

To create the 1st level of categories, you only need to **make sure that the parent_ID is "\N"**    

**Creating sub-categories:**    

To create sub categories, you need to point to the parent_ID that you want the subcategory to be under to.     
For example: In the included _node_struct.csv_ , The "Online" Category is under "Multiplayer". The "Multiplayer" Category has ID: 2, we then put "2" in parent_ID for "Online" category.    

**Formatting Category names with new lines**:     

The program automatically creates a new line for each category name that have space.     
For example: the category called "Music and Rhythm", the orange node for it will have 2 lines on it. 1st line would be "Music and" and the 2nd line is "Rhythm". The program replaced the space between "and" and "Rhythm" with a new line but NOT with "Music" and "and".     
In-between the word "Music" and "and" is a unicode character 255. This is used if you want 2 or more words to be in 1 line. You can create Unicode #255 by inputting ALT+255 (hold alt then key in 255 in the numpad then release alt).

# gamedb.csv    

_gamedb.csv_ Restrictions:    
1) ID must match the [SteamID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the game entry    

_gamedb.csv Column definitions:    
**ID**: The [SteamID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of a particular game    
**Name**: Name of the Game    
**CustomEx**: (Not yet implemented) Used for non-steam games    
**Categories**: Possible categories that the game will be under. Separate the categories using the "|" character if you the game to show up in multiple categories    
**Hidden**: (Not yet implemented) Hide the game from showing up    

## Creating Game Entries (Yellow Nodes)    

To create a new game category, go to the steam store link for the game and get last numerical part of the link. For Example: the link "http://store.steampowered.com/app/389730", the ID that you will type for it is 389730. Select the category ID(s) you want it to be included (based on _nodes_struct.csv_)

**Formatting games names that are too long**:     

The program automatically creates a new line for game names that have space. For example: the game called "Wrath Of The Fire God", the yellow node for it will have 4 lines on it.     
If you want it to let say only print 3 lines and have "Of The" to be in one line, then replace the space in-between "Of The" with ALT+255 (hold alt then key in 255 in the numpad then release alt)