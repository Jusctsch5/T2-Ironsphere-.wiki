The purpose of this page is to provide step-by-step instructions for installing Tribes 2 and the Ironsphere RPG mod.

### Setup
* Download Tribes 2 from http://www.tribesnext.com/ 
* Install Tribes 2
* Optional - Download the Tribes Next Patch and execute it. (Required for online play, not required for offline play)
* Choice - Do This:
* Navigate to the Tribes2\GameData directory.
* Clone the git repo from https://github.com/Jusctsch5/IS/commits/master.
* Or This:
* Download the zip file https://github.com/Jusctsch5/IS/archive/master.zip
* Extract the files seen to the related directory

### Creating and Joining a Server (LAN, Offline)
* Start the server via - run "Ironsphere Offline Server Start.bat"
* Run "Ironsphere Offline Play.bat"
* Go to Join Game, the previosuly created 
* Uncheck 'Dedicated Server' in Advanced Options
* Launch the game

### Creating and Joining a Server (Online)
* Start the server via - run "Ironsphere Online Server Start.bat"
* Verify that TribesNext can communicate with your server
* This will require opening up port 28000 on both your PC and router (via port forwarding)
* Run "Ironsphere Online Play.bat"
* Log in as your Tribes Next user
* Find the server (again, should be labeled appropriately), and join it

### Playing Offline without setting up a dedicated server
* Run "Ironsphere Offline Play.bat"
* Go to Host Game, Host a game. It should say IS
* Uncheck 'Dedicated Server' in Advanced Options
* Launch the game

### Gotchas:
* Make sure to run the mentioned batch files or else you may be greeted with this message:
"This is a TribesNext server. You must install the TribesNExt client to play. ..."
* This message also seems to imply that the TribesNext patch failed to apply across all files. I haven't had this issue, but now you're warned.
* New character can be created by creating a new profile







