This page covers how to get started with a brand new project using the ALSv4_CPP plugin. This guide will cover using the source build of the project and not the precompiled plugin. This is due to the fact that most project will require some edits to structs contained in the plugin to add more states to ALSv4.



### Starting a new project

Start up Unreal Engine and you will be greeted by this screen.

![](https://github.com/TwitchBlade/ALS-Wiki/blob/master/UEStartScreen.jpg?raw=true)

Select "Games" and click "Next" and you will be taken to this menu.

![](https://github.com/TwitchBlade/ALS-Wiki/blob/master/UESelectProject.jpg?raw=true)

This is the template selection menu. Since this is a start from scratch guide we will select "Blank" and click "Next" to take you to startup settings.

![](https://github.com/TwitchBlade/ALS-Wiki/blob/master/UEProjectSettingScreen.jpg)

In this menu it is important to make sure we switch to a C++ project. You will still be able to make everything in blueprints if you like but it is needed to compile the C++ plugin. It is also worth noting that if you never have used a C++ project your going to need to install Visual Studio and its required features. You can find a guide on how to do that [here](https://docs.unrealengine.com/en-US/Programming/Development/VisualStudioSetup/index.html). You can use VS2019 Community edition for this. This is where you would change your project name and save location so don't forget to do that before you move on.