With the `Developer` option enabled in the Configuration, the `Info` menu will have a section labelled "PROFILER", added in commit [<code>8291593</code>](https://github.com/PhoenixWhitefire/PhoenixEngine/commit/8291593ebc14b446dc09e6198d4538465e66c4b6) on the 16th of November, 2024. Here are the meanings of the labels in the tree, and their mitigations:

<h3><code>Frame</code></h3>

* The total frame time

<h3><code>Frame > PollEvents</code></h3>

* The Engine polling for window events
* Spikes are usually the result of the Player moving or resizing their game window
* No mitigation. Code should clamp their Delta Time to prevent side-effects, for example, the Physics engine clamps DT to a maximum of `1/30`

<h3><code>Frame > UpdateDescendants</code></h3>

* Going through the entire DataModel, updating any `GameObject`s (exclusively `Script`s, as only they have per-frame functionality)
* Reduce the number of Objects

<h3><code>Frame > UpdateDescendants > Scripts</code></h3>

* Time spent executing Luau scripts
* Optimize scripts

<h3><code>Frame > RecurseDataModel</code></h3>

* Going through the entire DataModel, collecting Objects to render, or Lights
* Reduce the number of Objects

<h3><code>Frame > PhysicsStep</code></h3>

* Everything related to Physics for that Frame
* Reduce physics simulation complexity (Objects with `PhysicsDynamics` or `PhysicsCollisions` enabled)
* The Physics simulation is skipped if there are no Objects with `PhysicsDynamics` enabled

<h3><code>Frame > PhysicsStep > ApplyGlobalForces</code></h3>

* Applying gravity and terminal velocity to Objects with `PhysicsDynamics` enabled
* Reduced number of Objects with `PhysicsDynamics`

<h3><code>Frame > PhysicsStep > MoveDynamics</code></h3>

* Moves Objects with `PhysicsDynamics` enabled
* Same mitigation as previos

<h3><code>Frame > PhysicsStep > ResolveCollisions</code></h3>

* Collision detection for Objects with `PhysicsDynamics` enabled
* Reduce number of Objects with Dynamics or Collisions
* No collision partitioning is done, so the number of checks performed is <code>([Number of Dynamics] x [Number of Collidables]) ^ 2</code>

<h3><code>Frame > DrawScene</code></h3>

* Everything related to rendering the scene
* Reduce scene complexity (geometry and lights)

<h3><code>Frame > DrawScene > CreateInstancingBuffer</code></h3>

* Populating the buffer of data used to draw instanced objects
* Reduce the number of Meshes in the scene, combine them into a fewer Meshes instead of having many Meshes that are identical

<h3><code>Frame > DrawScene > DrawInstanced > UploadInstancedData</code></h3>

* Uploading the Instancing buffer to the GPU
* Same mitigation as <code>CreateInstancingBuffer</code>

<h3><code>Frame > DrawMesh</code></h3>

* This is the draw call for post-processing
* Reduce the complexity of the `postprocessing.frag` shader, or disabling Post FX