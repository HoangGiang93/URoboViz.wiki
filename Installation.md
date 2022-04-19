Welcome to the URoboViz wiki!

# Installation on Ubuntu 20.04 using Visual Studio Code
### 1. Create a project in Unreal Engine (4.27.2 or latest version 5.0.0)
#### For Unreal Engine 4.27.2
* Get into Unreal Engine folder, type in Terminal
```
./Engine/Binaries/Linux/UE4Editor
```
* Choose **Games** and hit **Next**
<img src="https://user-images.githubusercontent.com/64316740/163894370-0745e3da-8b04-4ee4-9cb1-6edf84a66162.png" width="480">

* Choose **Blank** template and hit **Next**
<img src="https://user-images.githubusercontent.com/64316740/163894410-7bc13507-74a0-41d5-832b-f1c23c16cf1f.png" width="480">

* Choose **C++**, leave everything as default, choose a project name and hit **Create Project**
<img src="https://user-images.githubusercontent.com/64316740/163894472-8818a689-45c3-4eaf-8ccf-c1d491903d4b.png" width="480">

* This will take a while, go grab some coffee...
<img src="https://user-images.githubusercontent.com/64316740/163894606-76a8abcb-d113-40a3-8ad2-8a927f24fbdd.png" width="480">

* In the Menu Bar select **File**, right now you could see the option _Generate Visual Studio Code Project_ is greyed out. If you don't see this option, please open **Editor Preferences** in the Menu Bar. Then in tab General choose Source Code. Then in Source Code Editor choose Visual Studio Code
<img src="https://user-images.githubusercontent.com/64316740/163890351-a63dcc91-a4e8-4bdf-8c6f-e93c9f990d31.png" width="240">
<img src="https://user-images.githubusercontent.com/64316740/163891223-3f4c601b-9b5f-4348-8c3f-0b92dc8acd41.png" width="960">

* Eventually, the Visual Studio Code window will pop up. Now you can build this project using Visual Studio Code. Please press _Ctrl + Shift + B_ and type `<project_name>Editor Linux Development Build` to rebuild the project from the IDE. Don't forget the postfix `Editor` after the `<project_name>`!
<img src="https://user-images.githubusercontent.com/64316740/163894651-2cec7150-7213-49fd-bda8-ed3ce87d25b9.png" width="960">

#### For Unreal Engine 5.0.0

* Get into Unreal Engine folder, type in Terminal
```
./Engine/Binaries/Linux/UnrealEditor
```
* Choose **Games**, **Blank**, leave everything as default and hit **Create**
<img src="https://user-images.githubusercontent.com/64316740/163893806-6fe2ae9c-189f-4fc9-aca1-5e024b443f08.png" width="960">

* Now you can build the project with Visual Studio Code or any IDE. For example in Visual Studio Code you can press _Ctrl + Shift + B_ and type `<project_name>Editor Linux Development Build` to rebuild the project from the IDE. Don't forget the postfix `Editor` after the `<project_name>`!
<img src="https://user-images.githubusercontent.com/64316740/163895512-7d1d3305-c55c-4155-b6f8-e6a5a26bea10.png" width="960">

### 2. Setup the plugins (same for Unreal Engine 4.27.2 or 5.0.0)
* Create folder _Plugins_ inside the Project folder, clone these 3 repositories
```
git clone git@github.com:HoangGiang93/URoboViz.git
git clone git@github.com:robcog-iai/UROSBridge.git
git clone git@github.com:robcog-iai/UUtils.git
```

* Rebuild the project with the task `<project_name>Editor Linux Development Build`. The result should look like this
<img src="https://user-images.githubusercontent.com/64316740/163896124-44e4bde4-289a-46a9-a5cd-4797184cbe66.png" width="960">

* Press _Ctrl + Shift + D_ and choose `Launch <project_name>Editor (Development)`, then press _F5_. This whole compiling would take about 5 minutes
<img src="https://user-images.githubusercontent.com/64316740/163896565-36971cf3-bf0f-467c-a063-c264f1797d6d.png" width="960">

* In the end, the project will be compiled with plugins available. You can search for _Robo Manager_ in Tab **Place Actors**. If it does exist, the installation is finished successfully!
<img src="https://user-images.githubusercontent.com/64316740/163896921-70dad059-df45-43b8-9537-30972c724a50.png" width="960">