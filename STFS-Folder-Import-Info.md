# What Does an STFS Folder Import Do?
With an STFS Folder Import, the following information is obtained from valid files:
 - Game Title (As the Xbox 360 saw it)
 - Title ID (Required to use Continuum's game database)
 - Game Icon (Saved to the IconData folder)
 - Alternate Executables, including extra discs for multi-disc games and demos
 - Cover art in an _covers folder, named "cover0.jpg"
 - Kinect status (Used to warn about importing games that require Kinect, as Xenia doesn't have Kinect support)

Almost all of this is possible with a Manual Import, but all the data has to be provided yourself.
 
# How to do an STFS Folder Import
First, click this button in Continuum (Under the "Add a Game" button):

![image](https://github.com/user-attachments/assets/5add0ce6-3f0c-4856-bfdd-58d84a458a5a)

<br/><br/>

You will be prompted to enter a Folder Filepath:

![image](https://github.com/user-attachments/assets/3a749b62-4718-4ca0-9b25-189e9e65d9e6)

<br/><br/>

Heading over to File Explorer, this is the directory we want the path of:

<img width="511" alt="image" src="https://github.com/user-attachments/assets/bad73736-cfb9-4d81-aa5b-9235a774a0a1">

<br/><br/>

Content files are inside these folders -- this is how files will appear off an unmodified Xbox 360. Do not change these folder names, but feel free to change the Title ID to any name, like how this example renamed the folder to "Forza Motorsport 2".

For reference, this is what the inside of one of these folders looks like:

<img width="529" alt="image" src="https://github.com/user-attachments/assets/90d95d3f-6958-4aea-8f75-5aab7917d808">

<br/><br/>

And other types of content, like DLC or XBLA games:

<img width="527" alt="image" src="https://github.com/user-attachments/assets/52061b64-c631-4851-83bb-5d78022032e6">

<br/><br/>

Additionally, a folder named "_covers" with a file inside named "cover0.jpg" will automatically be imported with an STFS Folder Import.

Now, copy the filepath in the address bar. In the example's case, it would be "P:\360 Stuff\Content\0000000000000000\Forza Motorsport 2". You can paste this into Continuum with Ctrl+V.

<img width="1146" alt="image" src="https://github.com/user-attachments/assets/78d5c229-ea83-4076-aeb7-775e7184501e">

<br/><br/>

This prompt will appear after entering the filepath. Click "OK" to continue and add the game. From here, you can adjust settings, or adjust them later.
