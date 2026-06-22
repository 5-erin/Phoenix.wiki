## Interface

After launching the Editor, you will be presented with the Start Page.

<img alt="Start Page" src="https://github.com/user-attachments/assets/60649bc0-ddc1-4a99-b3ca-659689d1167c" />
<center><p><i>Start page - Recent Projects tab</i></p></center>

By default, you begin in the Recents tab. This shows all Projects you have opened, ordered by last viewed. Alternatively, you can use the All Projects tab by clicking the File image button, below the Clock icon on the left-hand sidebar. This shows every Project you have created. Projects are stored in the `projects/` directory.

You can create a new Project by using the `+` button in the sidebar, or by using `File` > `New` from the menu bar at the top of the screen. The Project will be created immediately, without having a configuration step. By default, new Projects will be given the name "`New Project <X>`", where `X` is a number. You may change the name of your Project by using the `File` > `Project Settings` menu from the menu bar.

The Editor supports opening a Code Editor of your choice upon loading a Project, or through `File` > `Open in Code Editor`. This behaviour may be configured through the `File` > `Settings` menu.

By default, the Editor will attempt to launch Visual Studio Code as a companion Script Editor whenever you open a project. This behaviour may be disabled, or modified to open any other Text Editor of your choosing, through `File` > `Settings` in the menu bar.

<img alt="New Project - Default View" src="https://github.com/user-attachments/assets/722635c9-fd40-4228-8126-a5d80d096192" />
<center><p><i>New Project - Default view</i></p></center>

<img alt="New Project - Ribbon Bar visible" src="https://github.com/user-attachments/assets/086cecec-82ef-4286-b657-ebebd447f916" />
<center><p><i>Ribbon tab visible</i></p></center>

<img alt="Home tab of Ribbon bar" src="https://github.com/user-attachments/assets/37e8d07d-be69-4d0c-9e56-cef8fc9ff5f3" />
<center><p><i>Home tab</i></p></center>

<img alt="Tools tab of Ribbon bar" src="https://github.com/user-attachments/assets/e5906117-a4ab-42b1-b9e2-740d7f19c17a" />
<center><p><i>Tools tab</i></p></center>

<img alt="Plugins tab of Ribbon bar" src="https://github.com/user-attachments/assets/7a443d54-e625-435e-8021-8a115e5be963" />
<center><p><i>Plugins tab</i></p></center>

## Objects

Objects are pretty important for any scene. You can use the Explorer to create Objects and add them to your hierarchy:

<img alt="Explorer - Insert Object" src="https://github.com/user-attachments/assets/fb62760b-b31b-4d2d-931e-5f26fbda6560" />

Clicking the `+` icon on Workspace (the root of the 3D scene) will open a prompt to insert a new Object, with the Workspace as its hierarchical parent.

<img alt="Explorer - Insert Object selection" src="https://github.com/user-attachments/assets/dc8b7d83-e872-4979-8412-75968d7ef9de" />

Here, a `Mesh` object has been created, and the <kbd>S</kbd> key has been pressed to move the Camera backward to bring it into frame:

<img alt="New Mesh object in Viewport, obscured by Gizmo handles" src="https://github.com/user-attachments/assets/c1fd1a93-2aa9-478d-a25b-00fc64d1a816" />

Because the Gizmo is enabled in the Home tab, we can see the Move handles obscuring the Mesh. The Gizmo will be disabled so we can get a better look at our Mesh.

<img alt="Mesh" src="https://github.com/user-attachments/assets/3a02391d-f62c-43f6-850f-a4a703de68ba" />

We can change certain visual and non-visual properties of the Mesh with the Properties window. For instance, the `Tint` property controls how the Mesh is colored.

<img alt="Red cube with Properties window" src="https://github.com/user-attachments/assets/0005871d-873e-421a-95d0-c8e7c6083f76" />

Here, the Camera has also been rotated to get a better view.

## Components

Components determine what properties and functionality Objects have. You may have an Object with no Components, however it will not have any functionality:

<img alt="Properties window of Object with no Components" src="https://github.com/user-attachments/assets/4b57b1fb-5517-4bb7-9852-023cd628a1ea" />

We can add Components by using the `+` in the section just below the header of the Properties window.

<img alt="Add Components selector" src="https://github.com/user-attachments/assets/d4e12b93-6d7e-48c4-9296-80eca7f0fe66" />

Certain Components may automatically add other Components that are required for them to function. For instance, `PointLight` components will add a `Transform` component upon being inserted.

You can right-click on the icon of the component that appears in the Components section of the Properties window to remove the component from the Object, or view its API:

<img alt="Mesh component with 'View' or 'Remove' prompt" src="https://github.com/user-attachments/assets/48d9560a-ee95-4525-810b-129338d75de0" />

<img alt="Documentation Viewer of Mesh component" src="https://github.com/user-attachments/assets/871e85fa-a067-43e2-8f8a-0690199a782c" />
<center><p><i>Documentation Viewer</i></p></center>

## Scripting

The Engine can launch multiple Scripts upon startup. You may create Scripts directly within the Editor by using the `Scripts` window, docked to the same location as the Explorer:

<img alt="Scripts Viewer" src="https://github.com/user-attachments/assets/fb1c8a72-97b1-4824-a4b3-c1ad8d9f392c" />

By default, the Editor will create a `Main.luau` script in the `live` directory. The `live` directory contains all Scripts that you wish to run at startup of the game. Using the Play button in the Home tab of the Ribbon bar, or pressing the <kbd>F5</kbd> key to start a playtest, the behaviour of the `Main.luau` script can be observed: It prints `Hello, World!` to the Output.

Double-clicking `Main.luau` in the Scripts window will open it in the built-in Script Editor:

<img alt="Text Editor with Luau script syntax highlighting" src="https://github.com/user-attachments/assets/5e58b9c1-49a9-4d83-afa3-bc21a3770653" />

For more information on the Scripting API, see:
* https://luau.org/library
* [API - Script Environment](https://github.com/PhoenixWhitefire/PhoenixEngine/wiki/API-%E2%80%90-Script-Environment)
* [API - Components](https://github.com/PhoenixWhitefire/PhoenixEngine/wiki/API-%E2%80%90-Components)

### Integration with [Luau LSP](https://github.com/JohnnyMorganz/luau-lsp)

The Editor has API **Definition** and **Documentation** intended for use with Luau LSP. Usage of Definition files (which describe the types and globals available in the Phoenix Engine Luau runtime) requires enabling the **New Solver** option in Luau LSP settings.

1. In Luau LSP settings, change **Platform** to `standard`
2. Turn on the **Enable New Solver** option
3. Add the file `lsp/phoenix.d.luau`, present in the Editor's installation, _by absolute path_, to the **Definition Files** list with the **Item** being `phoenix`
4. Add the file `lsp/phoenix.json` to the **Documentation Files** list _by absolute path_
5. Use <kbd>CTRL</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> and search and use the `Luau: Reload Language Server` action, or use some other method to reload the LSP