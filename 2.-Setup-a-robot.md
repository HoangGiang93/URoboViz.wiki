# Setup a robot
### 1. Import a robot from FBX Format using [urdf_importer](https://github.com/HoangGiang93/urdf_importer)
* Suppose you already have a robot in FBX Format with textures, click on **Import**, search for the .fbx file and click **Open**
<img src="https://user-images.githubusercontent.com/64316740/163897662-dc538432-0014-4cf4-b1f9-6ef3ccb09483.png" width="480">

* Tick on **Skeletal Mesh**, untick on **Create Physics Asset**, leave everything else as default and hit **Import All**
<img src="https://user-images.githubusercontent.com/64316740/163898091-61451172-3b3b-48b8-8f6a-ce397dfd2ec8.png" width="480">

### 2. Create robot anim to control the bone position
* Right click on the Content Browser / Content Drawer, choose _Animation_ -> _Animation Blueprint_
<img src="https://user-images.githubusercontent.com/64316740/163898566-6a069953-1d2f-4700-9007-8b818b2e2b22.png" width="480">

* Choose the correct **Skeleton** and Parent Class: **RoboAnim** then hit **Create**
<img src="https://user-images.githubusercontent.com/64316740/163898764-d3dc3c26-e78b-4d79-9cd3-8ae8a62a8f88.png" width="720">

* Rename the created Animation Blueprint as your choice and open it
<img src="https://user-images.githubusercontent.com/64316740/163899360-1ecadc7b-d7d1-4b29-b96f-38d19f88c23c.png" width="720">

* In **AnimGraph** right click in the graph, search for **Get Joint Positions** and **Modify Bones**
<img src="https://user-images.githubusercontent.com/64316740/163899258-80ebb24c-98e9-4f3c-b2c0-868dce873d83.png" width="720">

* Connect the nodes as follows and hit **Compile** and **Save**
<img src="https://user-images.githubusercontent.com/64316740/163899266-6d7abda6-5921-4f72-b6fb-423c5c929f16.png" width="720">

### 3. Use the robot anim
* Drag the skeletal mesh of the robot from _Content Browser / Content Drawer_ to the _Viewport_, select in _Anim Class_ the correct _Animation Blueprint_
<img src="https://user-images.githubusercontent.com/64316740/163899640-f30f8df8-61e5-42b8-bd22-5500d0b90bf4.png" width="960">

