# APIs of specific `GameObject` Classes

Different Object Classes (usually) exist to provide different functionality by having new APIs for Scripts to use, here they all are.

## `Attachment`
*`GameObject` -> `Attachment`*

* Moves along with it's ancestor `Base3D`, offset by it's `LocalTransform` and intermediate ancestral `Attachment`s

### Members:
* `LocalTransform: Matrix`: It's offset from it's nearest `Base3D` ancestor, further offset by intermediate `Attachment`s between them
* `WorldTransform: Matrix`: It's overall Transformation in the world (read-only)

## `Base3D`
*`GameObject` -> `Base3D`*

* A renderable, 3D object

### Members:
* `Transform: Matrix`: Where it is in 3D space
* `Size: Vector3`: It's size
* `Material: string`: The name of the `.mtl` in `resources/materials` it should use
* Tint: Color`: The Color it should be tinted with
* `Transparency: number`: It's transparency/translucency
* `RoughnessFactor: number`: Roughness modifier
* `MetallnessFactor: number`: Metallness modifier
* `PhysicsDynamics: boolean`: Whether the Physics Engine should apply forces to it
* `PhysicsCollisions: boolean`: Whether other physics objects can collide with it
* `Density: number`: It's density (`Mass = Density * Size`)
* `Friction: number`: Fraction of Velocity it should lose per second while in contact with another object while `PhysicsDynamics` is `true`
* `LinearVelocity: Vector3`: It's velocity
* `FaceCulling: number`: An integer. `0` means no culling, `1` to cull it's "back" faces, and `2` to cull it's "front" faces
* `CastsShadows: book: Whether or not the Object is rendered in Shadow Maps to cast shadows 

## `Camera`
*`GameObject` -> `Camera`*

* A 3D camera

### Members:
* `GenericMovement: boolean`: Whether it is affected by the built-in controller (`W`/`A`/`S`/`D` horizontal movement, `Q`/ `E` vertical, Mouse to look around)
* `FieldOfView: number`: The field-of-view. By default `70`
* `Transform: Matrix`: Where it is in 3D space

## `DataModel`
*`GameObject` -> `DataModel`*

* The root of the scene

### Methods:
* `Close`: Closes the application

## `Model`
*`GameObject` -> `Model`*

* A container

## `ParticleEmitter`
*`GameObject` -> `ParticleEmitter`*

* An emitter of 2D particles
* Not functional

### Members:
* `EmitterEnabled: boolean`: Whether the emitter should emit new particles
* `Rate: number`: An integer indicating how many particles should be emitted per second (must be above or equal to `0`)
* `MaxParticles: number`: An integer indicating the maximum number of particles that can be owned by the Emitter at any given time (must be above or equal to `0`)
* `Lifetime: Vector3`: The X and Y components act as a range of how long any particle can last, in seconds
* `Offset: Vector3`: The position in 3D space of the Emitter

## `Script`
*`GameObject` -> `Script`*

* A Luau script

### Members:
* `SourceFile: string`: The File the Script is executing. Changing this to a valid File immediately reloads the Script *if* it is a descendant of the `DataModel` (i.e. `game`). To forcefully reload it, `:Reload` should be used
* `:Reload()`: Re-compiles the Source file and runs it from the beginning 

## `Sound`
*`GameObject` -> `Attachment` -> `Sound`*

* A sound

### Members:
* `SoundFile: string`
* `Playing: boolean`
* `Looped: boolean`
* `Position: number`: Position of playback 
* `Length: number`: Read-only

### Methods:
* `Reload`: Reloads the contents of the Script and runs the code

## `Light`
*`GameObject` -> `Attachment` -> `Light`*

* This is the first abstract Object in this list, meaning it has no functionality. The *actual* light sources are further down

### Members:
* `LightColor: Color`: The color of the Light
* `Brightness: number`: How bright the Light is
* `Shadows: boolean`: Whether the Light can render shadows

## `DirectionalLight`
*`GameObject` -> `Light` -> `DirectionalLight`*

* This is the first clear example of "inheritance": `DirectionalLight` has all the properties `Light`s have because it *inherits* them
* Intended to model a large light source infinitely far away, like the Sun

### Members:
* `Direction: Vector3`: The direction light is emitted from

## `ParticleEmitter`
*`GameObject` -> `Attachment` -> `ParticleEmitter`*

* Emits textures quads that fade out

### Members:
* `EmitterEnabled: bool`: Whether to actively emit particles
* `Rate: Integer`: Frequency of particle emission 

## `PointLight`
*`GameObject` -> `Attachment` -> `Light` -> `PointLight`*

* A light source emitting light omnidirectionally from it's `Position`

### Members:
* `Range: number`: How far light is emitted. **If `>= 0`, the `Range` is used and attenuation is linear, otherwise the formula `R = 1/D^2`, where `D` is the distance of any point in 3D space having it's lighting calculated from the `PointLight`, is used for real-world attenuation**

## `SpotLight`
*`GameObject` -> `Attachment` -> `Light` -> `SpotLight`*

* A spotlight
* Not functional

### Members:
* `Range: number`: How far light is emitted
* Angle: number`: The Field-of-View (in radians) of light emission

## `Workspace`
*`GameObject` -> `Model` -> `Workspace`*

* The container used for storing the main parts of a scene (3D objects)
* If this is `Destroy`'d, the application closes

### Members:
* `SceneCamera: GameObject`: The `Camera` the Player sees the world through. If set to `nil`, a *fallback* is created at the origin.
* `:ScreenPointToRay( { X: number, Y: number }, Length: number): Vector3`: Converts the provided X and Y screen coordinates to a world-space vector, with the length provided or `1` by default

## `Primitive`
*`GameObject` -> `Base3D` -> `Primitive`*

* A simple polyhedron

### Members:
* `Shape: number`: An integer describing the desired polyhedron. `0` is Cube

## `Mesh`
*`GameObject` -> `Base3D` -> `Mesh`*

* A Mesh composed of triangles

### Members:
* `Asset: string`: The path to the underlying `.mesh` file

## `Example`
*`GameObject` -> `Script` -> `Example`*

* An Example Object, meant to show how `GameObject`s can be defined and created in the code
* Not intended to have useful functionality outside of teaching the codebase
* Represented by the  `Object_Example` class in `src/decl/gameobject/Example.hpp` and `src/impl/gameobject/Example.cpp`
* Upon the creation of this Object, it attempts to execute the script `scripts/safe-space.luau`

### Members:
* `Value1: boolean`: A read-write `boolean`
* `Value2: number`: A read-write integer
* `Value3: number`: A read-write `number`
* `Value4: string`: A read-only `string`
* `Value5: Vector3`: A read-write `Vector3`

### Methods:
* `Greet({ string }, bool): (string, string)`: Returns two `string`s, the `Name` of the Example, and a greeting. The greeting is for people whose names are provided in the first argument, but is just the Example being sad if none are. Message is suffixed with a maniacal, evil, dastardly laugh if `true` is given as the second argument.
* `GiveUp`: Closes the application