# On this page I'll describe what GL Does

## At launch time

All these actions are optional, users can choose to disable them in the preferences window.

First, it checks for updates: it connects to the server to grab the last version number (or alpha version if enabled). If a new version is present it asks the user if he wants to install it.

Second, it [[updates server data]] by connecting to a page on F95, you have to be connected to access this page so it connects to an F95 account that I created only for this purpose.

Last it checks for updates on the GL server. It sends as a parameter the last time it was checked and the server sends back a JSON containing updates since this date. If there is anything new the updates window is opened. 

## data received from the GL server

Fields are :
* ID : games ID server side
* CreationDate : Datetime storing date at wich the game had been added
* UpdateDate : Datetime of the last update
* Name : game's name (string)
* Author : game's developer name (string)
* Version : game last version (string)
* SiteLink : link to the creator's site (string)
* IDForum : thread ID in the F95 forum (int)
* Tags :  array of strings containing the game's tags
* Prefixes : array of strings containing the game's prefixes


## data storage

Local storage contains more data than server storage:

* ID : local games ID 
* IDDistant : Games ID server side (int)
* UpdateDate : Datetime of the last update (or creation date)
* Name : game's name (string)
* LastVersion : game's last version (string)
* LocalVersion : game's local version (if installed)
* SiteLink : link to the creator's site
* IDForum : thread ID in the F95 forum
* Path : path to the game's file to be launched (could be exe, HTML...)
* Owned : is the games installed (boolean) 
* Fav : is the game favorited (boolean)
* Finished : is the game finished (boolean)
* FinishedVersion : Game's finished version (string)
* TimeLaunched : number of times the game was launched (int)
* DateLaunched : date of the last time the game was launched (datetime)
* RepSize : size of the directory containing the game (int)



## Windows

