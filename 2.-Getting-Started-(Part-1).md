Let's fire up STIM and make a simple game.

# Review the UI
Before we make a simple IF story, let's get familiar with the STIM interface:

<img src="images/explorer_l4CcRBVwHG.png" height="300px"/>

## The first row of buttons:
* *New STIM* : start a new game. This will prompt you to name your game. This name will also be the name of the zip file that is created when you Export Game ( see below)
* *Save STIM* : This will automatically save your game using the name you chose when you hit "New STIM" or if you changed it by selecting the (gear) icon. ( see below)
* *Load STIM* : Choosing this will prompt you for a name. This name is the one you previously saved in the past. This game file is saved as a JSON string in your browser's localstorage. **Warning** if you delete your localstorage, it will erase all your saved games. You can easily import an exported zip file. ( see below )

## The second row of buttons:
* *Import HTML* : click this and choose a zip file that has been previously created by STIM as an export. It will open the zip file, extract the JSON data, and load it in as a game. It uses the name of the zip file as the name of the game. Since importing and exporting HTML is very easy for STIM, you can use the exported zip as a sort of "save file" instead of depending on the localstorage in your browser. 
* *Export HTML* : click this and STIM will generate a zip file as a exported game. It includes an index.html file, the JSON based version of your game data, and a runtime that will run your game. This zip file is ready to be imported into sites such as [itch.io](https://itch.io). This is also the "default format" for STIM games. You can re-import this game at any time and use it to send a copy of your game to someone else to use. NOTE you need to play the game via a server. It may not work if you just open the `index.html` file from your browser. If you have Python, you can start a server with [one line of code](https://www.garyrobinson.net/2004/03/one_line_python.html)

## The third row of buttons:
* *Gear Icon* : Click this icon to see the Game Settings. Right now all this has is the Game Title. Change this to change the title of your game and the name the app will use to save your game in LocalStorage, or ZIP file name.
* *Reorder Icon* : Click this to see a Reorder Blocks dialog. If you want to rearrange your choice and text blocks simply click on one of the rows to move it up or down one row.
* *Info Icon* : Click this to find out more about this project. Brings you to the readme on GitHub.
* *Reload Icon* : Click this if there's some reason you just want to start over from scratch. Simple way to reload the page. Note all unsaved work will be *lost*

## Parts

Under all the buttons we see a region labeled "Parts" These are your building blocks for making your Interactive Fiction work. Everything in STIM is read from the TOP down. So when you organize your blocks, realize that text blocks above will show up before text blocks below. Also, when the engine hits a "Choice" block, it will stop rendering and display the choices. Clicking a choice will resume the flow of rendering text blocks from the bloc that matches the Label in the Choice block. 

* *Text Block* : This brings up a dialog with two fields. The first is a Label. This label is invisible to the game but defines how that block will be referenced inside the game. Any Link that uses that Label will render that block's text below it.
* *Choice Block*  : This brings up a dialog that displays all the "choices" you want the player to make. The text is what will display in the game. The link is the Label for a text block to render below this choice.
  * Plus: add a new Choice row.
  * Minus: click a checkbox next to a choice and press this to delete the row.
  * Up/Down: ( not yet implemented )



