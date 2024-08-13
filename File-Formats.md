# Custom File Formats

All formats are in human-readable JSON. They are as follows:
* [`.world`](#world)
* [`.mtl`](#mtl)
* [`.shp`](#shp)

The File Structure and contents are not strictly enforced, it is "duck-typed" if you will; only the specified keys have to conform to the documented rules. If the rules are not followed, the Engine will most likely crash as there are little to no safety checks. Everything in the file structure template is ordered in the order the Engine checks them.

As these are all represented in JSON, optional keys will be represented in the same way: With a `?` prefix indicating the key need not be present.

## WORLD
Represents a "Scene". The Engine can load two versions. An important detail is that both define _values_ the same, `Vector3`s are still length-3 Arrays of `double`s etc. Additionally, Material Names are formatted into the string `resources/materials/[NAME].mtl`.

### Version 1 (Legacy)
The pre- API-Reflection format. This hardcodes (almost) every engine interaction down to three types: `Primitive` cubes, `Mesh`es, and `Light`s.

Likewise, it comprises of three main "nodes", "props", "parts", and "lights". Only `props` is optional.

The File Structure is as follows:

```json
{
    "?props": [
        {
            "path": "<STRING>",
            "position": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "orient": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "size": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "?name": "<STRING>",
            "?facecull": "<none OR front OR back, DEFAULT back>",
            "?has_transparency": "Value does not matter, if this key exists at all, it will be counted as `true`.",
            "?computePhysics": <0 OR 1, DEFAULT 0>
        }
    ],
    
    "parts": [
        {
            "type": "MeshPart",
            "?name": "<STRING>",
            "position": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "orient": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "?color": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "size": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "material": "<STRING>",
            "computePhysics": <0 OR 1, DEFAULT 0>
        }
    ],
    
    "lights": [
        {
            "type": <DirectionalLight OR PointLight, OR ANY GAMEOBJECT CLASSNAME>,
            "position": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "color": [<DOUBLE>, <DOUBLE>, <DOUBLE>],
            "range": <DOUBLE, PointLight ONLY>
        }
    ]
}
```

### Version 2
Post- API-Reflection, there is no longer a need to hardcode all these property names and `GameObject`s. Instead, any Property a `GameObject` exposes, can be set, and the only hardcoded one is the `ClassName`.

To allow the Engine to differentiate between the two versions, this one also starts with a small version header.

The File Structure is as follows:

```json
#VERSION 002.00
{
    "GameObjects": [
        {
            "ClassName": "The Class Name of the GameObject, such as Primitive, Mesh, or DirectionalLight",
            "Name": "The name of the GameObject"
        }
    ]
}
```

* If `#VERSION ABC.XY` is not present, or does not resolve _exactly_ to the number `2`, then the Engine will assume it is formatted as a Version 1.
* There can be any amount of space between the `#VERSION 002.00` and `{`. The Engine will only attempt to parse contents of the file as JSON, which are succeeding the first `{` present.
* _Version 2's_ cannot load `Mesh`es, as that requires calls to several C++ functions that the Setter does not perform. The `Asset` property of the `Mesh` will be set, but it will have no effect.

The parser for this version can also generate a few warnings and print them to the Console/Log file:
* `Deserialization warning: Member '<M>' is not defined in the API for the Class <C> (Name: '<N>')!`: `M` is a Property that `GameObject` `C` has not declared, i.e. it doesn't exist, and the File probably just has it mis-spelled. The name of the `GameObject` is also given as `N`.
* `Deserialization error: Member '<M>' of <C> '<N>' is read-only!`: The `GameObject` of class `C` with the name `N` declared the Property `M` as read-only and not set-able. One such example of a Property that can only be read, is `ClassName`, which exists as a special exception in parser, as even though it will iterate over the entire definition, it will skip over the `ClassName` key once it reaches it to avoid generating this warning for every defined Object.
* `Deserialization warning: Not reading prop '<M>' of class <C> because it's type (<T>) is unknown`: The Property `M` exists in the `GameObject` Class `C`, but the parser doesn't know how to read it's value given in the File. The Type ID is also given as `T`, it is an Index for the `Reflection::ValueType` Enum.

## MTL
Represents a "Material". Expected to be within the `resources/materials` directory.

The File Structure is as follows:

```json
{
    "?shaderprogram": "<NAME OF A SHADERPROGRAM, DEFAULT worldUber>",
    "?specular": "<PATH TO A SPECULAR MAP IN resources/",
    "?translucency": <true OR false, DEFAULT false>,
    "?albedo": "<PATH TO A DIFFUSE/ALBEDO TEXTURE IN resources/",
    "?specExponent": <FLOAT, DEFAULT 32>,
    "?specMultiply": <FLOAT, DEFAULT 1>
}
```

* If a Material cannot be found, it defaults to the `err` material.
* If the Shader Program cannot be found, it defaults to the `error` Program.
* If any Textures fail to be found, they default to the Error texture.

## SHP
Represents a "Shader Program", supporting the specification of Vertex, Fragment (pixel), and Geometry shaders, expected to reside in the the `resources/shaders/` directory along with them.

The File Structure is as follows:

```json
{
    "Vertex": "<FILE NAME OF THE VERTEX SHADER, INCLUDING THE EXTENSION>",
    "Fragment": "<FILE NAME OF THE FRAGMENT SHADER, INCLUDING THE EXTENSION>",
    "?Geometry": "<FILE NAME OF THE GEOMETRY SHADER, INCLUDING THE EXTENSION>"
}
```

* As the Engine only supports OpenGL at the moment, the Shaders are expected to be written in GLSL. Existing Shaders use Core Version 4.6, with the header `#version 460 core`, except for some which haven't been touched in some time which I had forgotten to update when I realized I didn't have to change any code to upgrade from Version 3.3, even these headers which don't generate any errors if they do not match.
* Shader Compilation Errors are fatal and will provide a crash message.
* If an invalid Program attempts to be loaded, it will fall back to the `error` Program, which uses the `error.frag` Shader and shades geometry bright magenta. If the fallback cannot be found, it will throw an Exception.