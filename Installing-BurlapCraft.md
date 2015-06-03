You will need to install Minecraft Forge. WikiHow has a [step-by-step tutorial](http://www.wikihow.com/Install-Minecraft-Forge) for installing Minecraft Forge and adding mods. We recommend disabling other mods before trying BurlapCraft.  We have tested these instructions on Ubuntu 14.04 and Mac; some version of them should work on other operating systems, but your mileage may vary. 

* You will need to get a copy of Forge source to setup your dev environment. You should get the **recommended** version of 1.7.10 [here](http://files.minecraftforge.net/maven/net/minecraftforge/forge/index_1.7.10.html).  Make sure to get the zip file. After it has downloaded, extract its contents (rename this folder to forge for convenience).
* Fire up your terminal/command window and navigate to the forge folder using the 'cd' command.
    Once you are within the forge folder in the terminal/command window, you will need to run the following command:
```
./gradlew setupDecompWorkspace --refresh-dependencies
```
This will download all the requirements to begin modding using Minecraft Forge.

* If you are on Linux or Max OS, you should always use `./gradlew` instead of `gradlew`. If this does not work, you can retry after running `chmod +x gradlew`.
* This guide uses Eclipse because it is the general preference for an IDE within the Minecraft modding community.  To set up the eclipse development environment, run the following command from within the forge folder:
```
./gradlew eclipse
```
* Once Eclipse is setup, your forge folder should contain the code for the example mod and should be good to go. To look at the code for the example mod, open Eclipse using the eclipse subdirectory within the forge folder as your workspace.
* Once you acquaint yourself with the structure of the example mod, install BurlapCraft into the development workspace by performing the following steps;  Because of the structure of gradle and Minecraft forge, we will create a new git repository and set BurlapCraft as a new remote:
  * Create a new git repository in the forge directory:
```
git init
```
  * Add BurlapCraft as a new remote:
```
git remote add origin https://github.com/h2r/burlapcraft
```
  * Fetch the BurlapCraft source code into your workspace:  
```
git fetch --all
```
  * Finally overwrite the example code with BurlapCraft:  
```
git reset --hard origin/master
```
and tell git to set the upstream branch
```
git branch --set-upstream-to=origin/master master
```
At this point, you should be able to push, pull and edit code in the BurlapCraft repository.  


* You will see a lot of errors within the project. This is because you need to add the BURLAP java code library to your project to resolve the missing dependencies. You can download the BURLAP jar [here](http://burlap.cs.brown.edu/burlap.jar).  Put it in the forge/libs directory so that the gradle build sees the jar, creating forge/libs if necessary.
* Once you have the BURLAP jar file, add it to Eclipse's class path; Right click on "Minecraft" in the Project Explorer, selecting "Properties"; Click on "Java Build Path" on the left hand side; Select the "Libraries" tab; Press "Add External JARs..."; Browse to and select the "burlap.jar" file; Click OK until done; Right click on "Minecraft" in the Project Explorer and select "Refresh". The errors should no longer be present.

Now you should be ready to start [using BurlapCraft] (https://github.com/h2r/burlapcraft/wiki/Using-BurlapCraft).



# Structure of BurlapCraft
* If you open Minecraft in your IDE, you should see a src/main sub directory within which you will find the com.kcaluru.burlapcraft package. This package contains all the java classes being used for the mod. The resources being used for the mod (for example: textures and names of user created blocks or items) are within the resources folder inside src/main. For the purpose of creating a new dungeon and solving it, you will not need to worry about the resources folder.
* BurlapCraft.java is our base mod class that contains some basic mod information (like the name and version) and also contains the initialization events. The code within the initialization events gets executed when you run the mod.
* Custom items and blocks that we created are stored in the item and block packages respectively. All the helper classes are within the helper package.
* We are using a real and a simulated domain for the purpose of learning and planning respectively. We map the simulated domain to the real domain to run actions actual Minecraft for planning.