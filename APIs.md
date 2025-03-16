# APIs

An incomplete list of all Scripting APIs provided by the Engine not present in Vanilla Luau.

## Globals

Functions available directly from the environment not tied to any specific objects.

#### `matrix_getv(Matrix: Matrix, Column: number, Row: number) : number`
* Returns the number at the provided `Column` and `Row` of the provided `Matrix`. `Column` and `Row` should be integers within the range `0` - `3`, but no bounds checking is done.

#### `matrix_setv(Matrix: Matrix, Column: number, Row: number, Value: number)`
* Set the number at the provided `Column` and `Row` of the provided `Matrix` to `Value`. `Column` and `Row` should be integers within the range `0` - `3`, but no bounds checking is done.

#### `input_keypressed(Key: string) : boolean`
* Returns whether the `Key` provided is being held down by the Player. Only the first character of the provided `string` is checked, which *must* be lowercase in the case of a letter.

Example:
```luau
print(`Is holding down the E key: {input_keypressed("e")}`)
```

#### `input_mouse_bdown(CheckLeftMouseButton: boolean) : boolean`
* Returns whether the left or right Mouse button is being held. Left can be specified by having `true` as the first parameter, right with `false`.

#### `input_mouse_getpos() : (number, number)`
* Returns the X and Y position of the Mouse as a tuple of integers.

#### `input_mouse_setlocked(Locked: boolean)`
* Sets whether the Mouse should be locked to the window and made invisible

#### `sleep(Seconds: number)` `[YIELDING]`
* Yields the Script for the specified number of seconds (**must be an integer**)
* "Yielding" APIs pause a Script's execution and allows other Scripts, as well as Engine code, to run
* If a Script never calls a yielding API and instead has an infinite loop, then the application will appear to hang as the Engine is never allowed to perform rendering or sample User or Operating System events

#### `mesh_get(Path: string)`
* Fetches the `.mesh` asset at the provided path and returns it as a dictionary:

```luau
local Mesh = {
  Vertices = {
    {
      Position = vector,
      Normal = vector,
      Color = Color,
      UV = { number, number}
    }
  },
  
  Indices = { number }
}
```

* This uses the same cache as the `.Asset` property of `Mesh` Objects, so Primitive meshes can also be indexed with, for example, "!Cube" and "!Blank"
* This *may* reload the mesh from file, if it was never used on that mesh before and if that mesh is not a Primitive mesh

#### `mesh_set(Name: string, Mesh: Dictionary)`
* Associates, internally, the provided `Mesh` Dictionary with the provided `Name`. This is like overwriting the file, but only applies to the active session, so whenever the Engine attempts to load a mesh from the Path overridden, it find the mesh specified instead.

#### `mesh_save(Name: string, Path: string)`
* Saves the Mesh associated with `Name` to a file at `Path`

#### `world_raycast(Origin: vector, CastVector: vector, IgnoreList: { GameObject }) : { Object: GameObject, Position: vector, Normal: vector }?`
* Casts a ray from `Origin` in the direction and of the magnitude of `CastVector`. If no intersections are detected, it returns `nil`

#### `world_aabbcast(AabbPosition: vector, AabbSize: vector, IgnoreList: { GameObject }) : { Object: GameObject, Position: vector, Normal: vector }?`
* Returns the Object intersecting with the provided Axis-Aligned Bounding Box the most. If no intersections are detected, it returns `nil`

#### `world_aabbquery(AabbPosition: vector, AabbSize: vector, IgnoreList: { GameObject }) : { GameObject }`
* Returns a list of the objects intersecting with the provided AABB. If no intersections are detected, it returns an empty table

#### `model_import(Path: string): { GameObject }`
* Imports the model at `Path`, and returns all the `Mesh`es in an Array
* File should be of *glTF* format, i.e. `.gltf` or `.glb`

#### `scene_save(RootNodes: { GameObject }, Path: string)`
* Serializes the provided array of `RootNodes`, including their children, and saves it to `Path`

#### `scene_load(Path: string): { GameObject }`
* Loads the Scene at `Path` and returns an array of it's Root Objects.

#### `imgui_begin(Title: string) : boolean`
* Begins a Dear ImGui widget, returning whether it is expanded

#### `imgui_end()`
* Ends the last Dear ImGui widget

#### `imgui_setitemtooltip(Tooltip: string)`
* Sets the tooltip of the last UI element

#### `imgui_item_hovered() : boolean`
* Returns whether the last UI element is being hovered-over

#### `imgui_item_clicked() : boolean`
* Returns whether the last UI element is being clicked

#### `imgui_text(Text: string)`
* Draws a text label

#### `imgui_image(Path: string, Width: number, Height: number)`
* Draws an image label. `Width` and `Height` are optional

#### `imgui_indent(Level: number)`
* Indents the succeeding set of UI elements with the specified additive level

#### `imgui_input_text(Name: string, Value: string) : string`
* Draws a text input box, containing the specified value and returning the modified value

#### `imgui_input_float(Name: string, Value: number) : number`
* Draws a decimal-number input box, containing the specified value and returning the modified value

#### `imgui_button(Text: string) : boolean`
* Draws a text button, returning whether it is being clicked

#### `imgui_textlink(Text: string) : boolean`
* Draws a hyperlink-style text label, returning whether it is being clicked

#### `imgui_checkbox(Name: string, Checked: boolean) : boolean`
* Draws a checkbox, set to the specified value and returning the modified value

#### `fd_inprogress() : boolean`
* Returns whether a File Dialog is currently active. Attempts to open another Dialog while there is one active will result in an error

#### `fd_save(StartingDirectory: string?, FilterName: string?, FileExtensionFilter: string?) : string?` `[YIELDING]`
* Prompts the User to select a path for a file to be saved at
* All parameters are optional
* `FilterName` is the human-readable name for the File Extension Filters you wish to place (such as `All Files` or `Image Files`)
* `FileExtensionFile` is a string of comma-separated file extensions
* If the User does not select a target file (e.g. by closing the Dialog), the function returns `nil`

#### `fd_open(StartingDirectory: string?, AllowMultipleFiles: boolean?, FilterName: string?, FileExtensionFilter: string?) : { string }` `[YIELDING]`
* Prompts the User to select one or more to open
* All parameters are optional
* `FilterName` is the human-readable name for the File Extension Filters you wish to place (such as `All Files` or `Image Files`)
* `FileExtensionFile` is a string of comma-separated file extensions
* If the User does not select any files (e.g. by closing the Dialog), the function returns an empty table

#### `file_read(Path: string): string`
* Reads the entire file at the provided path

#### `file_write(Path: string, Contents: string, PrependResourcesDirectory: boolean)`
* Overwrites the file at the provided path with the provided contents
* If `PrependResourcesDirectory` is `true`, the value of `ResourcesDirectory` from the Configuration File is prepended to the path 

#### `file_write_rcd(Path: string, Contents: string, PrependResourcesDirectory: boolean)`
* Same as `file_write`, but *R*ecursively *C*reates *D*irectories if they do not exist 

#### `conf_get(Key: string): any`
* Reads a value from the Configuration 

#### `json_parse(Json: string): {
[any]: any }`
* Parses a JSON string into a Luau table

#### `json_dump(Table: { [any]: any }): string`
* Converts the provided Table into a string that encodes a JSON table

## Datatypes

Custom types with functions and properties.

### `Color`
* A Color stored with Red, Green, and Blue components ranging from `0` to `1`

#### Constructors:

##### `Color.new(R: number, G: number, B: number)`
* Constructs a new `Color` with the values provided

#### Members:
* `R`, `G`, `B`: The Red, Green and Blue components

### `Matrix`
* A 4x4 Matrix

#### Constructors:

##### `Matrix.new()`
* Constructs a new, identity Matrix without any transformations

#### `Matrix.fromTranslation(Position: vector)`
* Constructs a new Matrix at the position of the given vector

##### `Matrix.fromTranslation(X: number, Y: number, Z: number)`
* Constructs a new Matrix at the given coordinates

##### `Matrix.fromEulerAnglesXYZ(X: number, Y: number, Z: number)`
* Constructs a new Matrix with the provided rotation in radians, rotated in the order X, Y, and then Z.

##### `Matrix.lookAt(Eye: vector, Target: vector)`
* Constructs a new Matrix at position `Eye` rotated to face toward `Target`

#### Members:
* `Position: vector`: The coordinates of the Matrix
* `Forward: vector`: A unit vector representing the Matrix's forward basis 

#### Operators:
* `*`: Multiply two Matrices to transform one by the other

### `GameObject`
* A Game Object

#### Constructors:

##### `GameObject.new(Class: string)`
* Constructs a new GameObject with the provided `Class`.

Base API - Functionality common to all Object Classes:

#### Members:
* `Name: string`: The name of the Object, usually it's `ClassName` by default
* `Class: string`: The name of the Class of the Object, specified in `GameObject.new`
* `ObjectId: number`: The ID of the Object, an integer. Remains the same throughout the session, but not guaranteed between sessions
* `Enabled: boolean`: Whether the Engine updates and recognizes this Object, essentially freezing it if it is disabled
* `Parent: GameObject`: The hierarchal parent of the Object, or `nil` if it does not have one
* `Exists: bool`: Whether or not the Object still exists. Will be `false` after calling `:Destroy`

#### Methods:
* `GetFullName() : string`: Returns the full, hierarchal path of the Object
* `IsA(Class: string) : boolean`: Returns whether the Class of the Object inherits from or is the specified Class, for example `Primitive:IsA("Base3D") -> true`, but `game:IsA("Script") -> false`
* `GetChildren() : { GameObject }`: Returns a list of the Object's direct children 
* `GetDescendants() : { GameObject }`: Returns all descendants of the Object (i.e. it's children, and their children, etc)
* `Duplicate() : GameObject`: Creates a duplicate of the Object
* `MergeWith( GameObject )`: Merges the Objects together, replacing descendants with the same name
* `Destroy()`: Marks the Object as "pending for destruction". This may or may not remove the Object from memory immediately, depending on whether the Engine is actively using the Object for some purpose

For Class-specific API, please check the *GameObject Classes* page.