Assets are stored in JSON, except for images. Schemas are as follows:
* Scenes (`*.world`)
* Meshes (`*.mesh`)
* Materials (`*.mtl`)
* Shader programs (`*.shp`)
* Engine configuration (`phoenix.conf`)

Scenes and Meshes both start with a preamble, and the JSON part is extracted through the substring containing all contents after the first `{`.

Check the files themselves to figure it out