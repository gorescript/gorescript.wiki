**Disclaimer:** Due to time constraints, these guides are by no means extensive. You'll have to figure out quite a bunch of stuff on your own.

### **How to run the development version of gorescript (/src folder)**

1. Download the assets zip from **[here](https://github.com/timeinvariant/gorescript/releases)**.
2. Unpack it into **/src/game**. You'll now have the **/src/game/assets** folder.
3. Install a local web server (IIS, Apache, etc) or use a distribution like XAMPP. Make sure you add **.ogg** and **.woff** as MIME types.
4. Let's say your web server address is **"localhost"** and you mapped gorescript to a folder 
**"localhost/gorescript"** on it. Then you need to run it from **"localhost/gorescript/src/game"**.

### **How to build and run gorescript (/build folder)**

1. Follow all the steps from the development version guide above.
2. Install **node.js**.
3. Open a command line window, go to the folder where you cloned the gorescript repository.
4. Run the following commands:

```
npm install
npm install grunt-cli -g
grunt
```

If everything went well, you should now have a **/build** folder next to the existing **/src** folder. 

So if you run the development version of gorescript from **"localhost/gorescript/src/game"**, you can now run the built version of the game from **"localhost/gorescript/build"**.

### **How to configure the save server for the map/voxel editors**

While gorescript is entirely a client-side application (it has no server-side code), the map and voxel editors use a small server-side script for saving maps and voxel meshes to your harddrive. This is simply to make editing and saving map/voxel files quicker.

The map editor can be accessed from **/src/map-editor**. The voxel editor can be accessed from **/src/voxel-editor**.

The editors have a **"Save map"** (map editor) and **"Export to server"** (voxel editor) button on the right-hand menu. For this to work properly, you need to be running a node.js server locally. The editors expect this to be at **"../../../node/urlrewrite/server"**, so if you're running, let's say, the map editor from **"localhost/gorescript/src/map-editor"**, then the node server should be at **"localhost/node/urlrewrite/server"**.

I personally use [iisnode](https://github.com/tjanczuk/iisnode) to run a node.js server. It's nice because it lets IIS manage the server, so you don't need to start it manually. Read the documentation there on how to install it.

After installing it, you should be able to access it at **"localhost/node"**. Open IIS Manager and under the web site you're using (e.g. **Default Web Site**), change the physical path of the **node** application to the **server** subfolder of the folder where you cloned the gorescript repository.

For example, if you cloned it to **C:\gorescript**, the physical path should be **C:\gorescript\src\server**.

You should now be able to access the gorescript server script at **"http://localhost/node/urlrewrite/server"**. If everything went well, accessing it should display the following text only:

```
what
```

And you should now be able to use the save/export editor buttons, which will save maps to **/src/game/assets/maps** and voxel meshes to **/src/game/assets/voxel-meshes**, respectively.

### **How to use the map editor**

Take a look [here](http://timeinvariant.com/gorescript/#tools) for a short description of each editor.

A very basic workflow for the map editor is as follows:

1. Use the default empty map or click on **Import map** to import an existing map (these can be found in **/src/game/assets/maps**).

2. While in segment mode (radio button from right-hand menu), draw segments to create polygons. Hold down the middle mouse button to move. Use the scroll wheel to zoom.

3. Select these segments and click **Convert selected segments to sectors**.

4. Switch to sector mode to modify sector floor/ceiling heights, textures, flag door/elevator sectors etc.

5. Go back to segment mode and click **Regenerate sides** to generate walls from sectors. Be sure to this after any change you make in sector mode.

6. Use entity mode to add monsters/weapons/items. Make sure to select them and click **Compute Y for selected entities** to calculate their starting height (otherwise your entities may be spawned underground or above the ceiling).

7. Click **Save map** to save changes (assuming you configured the save server properly, see guide above).

### **How to use the map editor**

Take a look [here](http://timeinvariant.com/gorescript/#tools) for a short description of each editor.

A very basic workflow for the voxel editor is as follows:

1. Use the default 8-voxel cube or click on **Import voxel mesh** to import an existing voxel mesh (these can be found in **/src/game/assets/voxel-meshes**).

2. Use the palette on the right-hand menu to pick/change colors and flag glow colors.

3. Hold down the middle mouse button to rotate the mesh. Use the scroll wheel to zoom.

4. Hover the mouse cursor over any part of the mesh such that the cursor cube turns green. Left-click to place a new voxel at the current location, right-click to remove it.

5. Click **Save voxel mesh** to save changes (assuming you configured the save server properly, see guide above). The voxel editor uses a file format separate from the mesh format gorescript uses. Clicking this button will only save the voxel mesh (intermediary format) to **/src/game/assets/voxel-meshes** (assuming you configured the save server properly, see guide above).

6. To actually export the mesh to be used ingame, click **Export to OBJ (with .js extension)**. This will trigger a download of a zip archive. In this archive you'll find three files. For example, if the voxel mesh is called **"thing"**:

* **thing.js**: a standard OBJ file with the extension modified to .js, to be copied to **/src/game/assets/meshes**
* **thing.png**: an image with the color palette used, to be copied to **/src/game/assets/textures**
* **thing_glow.png**: another image, a glowmap, to be copied to **/src/game/assets/textures** as well