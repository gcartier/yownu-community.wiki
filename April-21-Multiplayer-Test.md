### Welcome to the first Yownu multiplayer test!

Multiplayer test will be on April 21 2016 at 7h30PM

#### Agreement

At this stage Yownu is not ready to be shared publicly, especially since for development purposes it currently contains copyrighted material from Warcraft and Minecraft. So by downloading Yownu, you agree to not redistribute it in whole or in part, including screenshots and videos.

#### Download
* Mac: https://drive.google.com/open?id=0B5Pn4h5wUvdhbXo4azVpSTZOMEU
* Windows: https://drive.google.com/open?id=0B5Pn4h5wUvdhWjFsekdNaEpwQWc
* Unix: Yownu's code is almost entirely multi-platform but OpenGL still needs to be integrated on Unix.

#### Logging in

In the welcome screen, press Join Multiplayer Test, choose an avatar, enter your avatar's name and press Connect

or

Press Multiplayer and then New
* Choose an avatar
* Server Name: anything you want
* Server Address: centro.iro.umontreal.ca
* Server Port: 50000
* Avatar Name: any name your want (see note below)

Press Connect

Note: Avatar names are not validated at the moment. Please use only filesystem friendly characters.

#### Server crashes
* Should the server crash, simply try to relog after a few minutes. If for some reason the server cannot be brought back up, this page will be used to communicate what is happening.

#### Yownu crashes

Should Yownu crash, try to include as much information as possible on what you where doing leading to the crash in your report.

* If Gambit was able to catch an exception, then you should be in Gambit's REPL. Do a ,be command and include the output in your report.
* Else, Jazz will try to generate a snapshot in the directory _~/.yownu/1.0.0/work/crashes_ on Mac and _C:\Home\\.yownu\1.0.0\work\crashes_ on Windows. Please attach any generated snapshot to your report.

Send to gucartier@gmail.com

#### Bugs, ideas, suggestions, ...
* During the test, simply use in-game chat to report any bug, idea, suggestion, ... as the chat transcript will be saved to the server.
* If you have a GitHub user and are interested in adding issues directly to the Yownu game repository, let me know and I'll add you as collaborator.
* You can also send email to gucartier@gmail.com.

#### What to test
* Anything really, but please make a special effort to build stuff as this test is really a preparation for a school project where Yownu will be used by the students to create a universe collaboratively. We could start building a castle and go on from there using the chat.
* For this test, focus should be on critical bugs, but please fell free to report anything you want.

#### For Minecrafters

Controls where highly influenced by Warcraft
* right drag to rotate player
* left drag to move camera independently
* W S to move forward and backward
* Q E to strafe left and right
* A D to rotate left and right
* control left drag to add blocks
* alt left drag to delete blocks
* control-alt drag to change blocks

This said, efforts where made to make it more minecraft friendly
* right click add block
* left click delete block
* while rotating the player by right drag, A D can be used to strafe
* shift mouse wheel to zoom in and out keeping mouse wheel to scroll belt
* A D is now used to strafe left and right
* R to open inventory

#### Notes
* The remote installer still has some minor quirks. Sometimes the progress bar stops before reaching the end. Relaunching the installer usually fixes the problem.