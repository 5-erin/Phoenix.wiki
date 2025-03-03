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

#### `sleep(Seconds: number)`
* Yields the Script for the specified number of seconds (**must be an integer**)

#### `mesh_get(Path: string)`
* Fetches the `.mesh` asset at the provided path and returns it as a dictionary:

```luau
local Mesh = {
  Vertices = {
    {
      Position = Vector3,
      Normal = Vector3,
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

#### `world_raycast(Origin: Vector3, Vector: Vector3, IgnoreList: { GameObject }) : { Object: GameObject, Position: Vector3, Normal: Vector3 }?`
* Casts a ray from `Origin` in the direction and of the magnitude of `Vector`. If no intersection is detected, it returns `nil`

#### `model_import(Path: string): { GameObject }`
* Imports the model at `Path`, and returns all the `Mesh`es in an Array
* File should be of *glTF* format, i.e. `.gltf` or `.glb`

#### `scene_save(RootNodes: { GameObject }, Path: string)`
* Serializes the provided array of `RootNodes`, including their children, and saves it to `Path`

#### `scene_load(Path: string): { GameObject }`
* Loads the Scene at `Path` and returns an array of it's Root Objects.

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

#### Methods:
* `__mul`: Transform one Matrix by another Matrix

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
* `Destroy()`: Deletes the Object from memory

For Class-specific API, please check the *GameObject Classes* page.