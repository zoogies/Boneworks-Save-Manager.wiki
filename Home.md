# Boneworks Save Manager
![boneworks gameplay image](https://steamcdn-a.akamaihd.net/steam/apps/823500/ss_f50e0ac29c65ceba9a6e61faa81751229b493a4c.1920x1080.jpg?t=1576000732)
Have you ever played Boneworks and wanted to be able to switch between multiple saves? Well, now you can.
## Demo and troubleshooting video
https://www.youtube.com/watch?v=w9Sd0vWI3rQ
## Prerequisites
For this application to work, you need to have windows 10 installed as well as boneworks installed on steam. **It does not matter if you have the ost or not, it will work regardless**.
## Installation
Under the releases tab you will find a .exe for BSM v1.1 which is what you want to download. If you would so like you can also just download the whole repo and build it for yourself instead. Upon launching BSM, it will install necessary application data to **C:\Users\USERNAME\Documents\BSM**.
### Why does BSM need elevated privileges when I launch it?
BSM needs an elevated level of privilege when you run it because the directory that boneworks data is stored in is protected and BSM will otherwise not be able to manipulate the files to manage your saves.
## General Usage
<a href="https://imgbb.com/"><img src="https://i.ibb.co/t4Cd6Gj/bsm1-1dark.png" alt="bsm1-1dark" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/4NBwXCF/bsm1-1light.png" alt="bsm1-1light" border="0"></a>
### Boneworks path
When you first install, you will receive some message boxes notifying you of installations of program files, these only show up on the first launch. Your boneworks data path will be automatically assumed, so check to see if it is correct and click the "?" button if you are having difficulties related to the boneworks save data path. 
### Profiles and getting a 100% unlock save
Upon installation, you wont have any profiles present. I recommend you immediately create a profile and click "Save To Profile" to backup your game to a profile. The application does not automatically come with a 100% unlocked sandbox save, so if you would like one to put in another profile you can download it [here](https://cdn.discordapp.com/attachments/654958807163600896/657699834760790029/resources1.dat). **PLEASE TAKE NOTE THAT THIS SAVE WILL NOT HAVE THE GUNS TAB BECAUSE IT RELIES ON THE DEPRECATED AMMO GUN MERGER.** If you want to apply this click the "browse BSM data" button and then open the folder of whichever profile you want to apply it to (**MAKE SURE YOU ARENT REPLACING YOUR BACKUP PROFILE IF YOU HAVE ONE**). From here drag and drop the file you downloaded into this folder named "resources1.dat" and allow it to replace the 1 file in the folder. To load this save make sure you have the profile you put the file in selected from the drop down and then click the "load profile" button to load it into boneworks.
## Contributions and modifications
I tried to comment my code fairly well but I'm almost positive its illegible to anyone other than me, if you do make a contribution make a fork and ill consider merging it.
## Support
If you would like to support this project and throw me a few dollars, you can do so at **paypal.me/ryzmuda**. This is obviously not required but tips are appreciated 😄
### Disclaimers
By downloading this you acknowledge that I am not liable to any damage to save data if it should occur.