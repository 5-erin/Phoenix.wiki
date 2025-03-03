Depending on whether you are on a `Release` build or not, you will have different Performance Tools available to you.

* In every build configuration, the `Info` widget will list FPS, Frame time, Draw calls, and will provide a simple frame time and memory usage breakdown by category:

![image](https://github.com/user-attachments/assets/2315febc-e953-43da-b1ce-832e25b7b3d4)

* In `Debug` and `RelTracy` builds specificlly, a button labelled "Start Profiling" will appear in the `Info` widget:

![image](https://github.com/user-attachments/assets/7e1e94af-bcea-4e5a-b3ed-6251bb0e28fa)

<h2>Invariant Tools</h2>

These ones are in every build.

<h3>Summary stats</h3>

![image](https://github.com/user-attachments/assets/3f27538e-7f01-4091-b1ee-f8745ed08ed8)


* FPS and Frame time are relatively self-explanatory
* "Draw calls" refer to individual requests sent to the GPU to render some geometry
* Every single Draw Call has a fixed cost that can add up quickly, which the Engine tries to minimize by "Instancing" geometry that is similar into one single Draw Call. "Similar" geometry is geometry that shares the same Mesh, Material, Metallness and Roughness factors
* Transparency is a special case, where translucent objects are in a separate Instancing group from opaque objects
* Other visual properties, such as Color, Transform and Size can all be modified without reducing the effectiveness of Instancing. Non-visual properties do not affect Instancing

<h3>Timers</h3>

![image](https://github.com/user-attachments/assets/8cf1ab4b-0683-4a83-bc6b-b3a50c871b85)

* Self-explanatory
* `EntireFrame` is equivalent to Frame Time in the prior `Summary Stats`

<h3>Heap</h3>

![image](https://github.com/user-attachments/assets/87dc05aa-c6c5-4f88-a78e-9196d89fbc58)

* `Default` refers to memory allocations that weren't assigned a category
* `Reflection` will most likely always be `0` unless a memory leak has occurred within the Engine

<h3>Sampling</h3>

![image](https://github.com/user-attachments/assets/94ea1762-3c78-4fa6-b9d0-a3b7a307f2a0)

* The `Begin sampling` button, while seemingly attached to the `Heap` section, samples all statistics
* It allows you to collect the statistics per-frame over any period of time, and then save them to a CSV file

<h2>Tracy</h2>

![image](https://github.com/user-attachments/assets/8178bd95-5b43-409f-aa63-e16f544844b4)

Assuming you are using a `Debug`, `RelTracy` or other custom build which has Tracy integration enabled, you will see the button `Start profiling` appear in the `Summary stats` section.

Additionally, assuming you have compiled the Tracy profiler in the manner the `README` suggests, clicking this button will launch an instance of it. If the button simply disappears without launching anything, then the Tracy profiler application binary is not in the expected directory or does not have the expected file name.

![image](https://github.com/user-attachments/assets/9b9b6819-819b-4250-a8d4-46978143e68a)

Tracy may be launched at start-up by providing the command-line argument `-tracyim`.