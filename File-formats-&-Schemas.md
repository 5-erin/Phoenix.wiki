Assets are stored in JSON, except for images (and Meshes as of [23rd Nov](https://github.com/PhoenixWhitefire/PhoenixEngine/commit/a076ad3730c2b0f189a040ab4af6f9ec55b9510c), which use a binary format in place of the JSON section). Schemas are as follows:
* Scenes (`*.world`/`*.hxscene`)
* Meshes (`*.hxmesh`)
* Materials (`*.mtl`)
* Shader programs (`*.shp`)
* Engine configuration (`phoenix.conf`)

Scenes and Meshes both start with a preamble, and the JSON part is extracted through the substring containing all contents after the first `{`.

Check the files themselves to figure it out