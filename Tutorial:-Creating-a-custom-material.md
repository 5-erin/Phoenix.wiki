**NOTE (12/01/2025):** This depends on features present in the `dev` branch

In this tutorial, you will be instructed on how to create brand new material the Engine can render with a custom Shader Pipeline.

## Setup
Firstly, you need to prepare your Development Environment, assuming it isn't already.

* Open your `phoenix.conf` in the root directory (i.e. the directory that contains the `resources` subdirectory)
* It should look something like this:

```json
{
  "DefaultWindowSize": [
    1280,
    720
  ],
  "Developer": true, // The important part
  "GameTitle": "PhoenixEngine",
  "ResourcesDirectory": "resources/",
  "RootScene": "scenes/root.world",
}
```

* Ensure that `Developer` is set to `true`, as this will enable all the necessary UIs

## The Shader Pipeline
From here on out, a "Shader Pipeline" will simply refer to a linking of 2 or 3 specific shaders: The Vertex and Fragment shader, and optionally, the Geometry shader. For the purposes of this tutorial, the Geometry shader will not be used. The Vertex and Fragment shader are *always* required for a valid Shader Pipeline. Pipelines are stored in the `resources/shaders` directory, as `.shp` JSON files.

Create a new Pipeline by navigating to the `resources/shaders` creating, and creating a new text file with the following contents:

```json
{
  "Vertex": "awesome.vert",
  "Fragment": "awesome.frag"
}
```

Name is something memorable like `awesome.shp`. Remember to have File Extensions visible so that you can change it's extension to `.shp`.

![image](https://github.com/user-attachments/assets/07574007-061f-4056-9799-ba368ae81363)

2. In the same directory, create the files `awesome.vert` and `awesome.frag`. These will contain your shader code

## The Material
A Material is simply a set of textures and a Shader Pipeline, that, at a high-level, describes how something looks in the Engine. Non- built-in Pipelines can only be loaded through Materials, so we must create a Material.

To create a Material, we don't need to manually create any files. Instead, the "Materials" window can be used:

![image](https://github.com/user-attachments/assets/0ccd4dbe-a112-4966-baa1-c5b9130297fa)

To create your Material, type the desired name into the box labelled "New blank material", and hit `Create`:

![image](https://github.com/user-attachments/assets/ecfc9b7c-fecf-4a25-b428-0c03c309e8b9)

Select your new Material from the "Loaded Materials" list:

![image](https://github.com/user-attachments/assets/7b04435f-e8a4-42ff-9a3b-f8b7464efdec)

Uh oh! Looks like the Material Editor has assigned an invalid default texture. Instead of `textures/materials/plastic.jpg`, it has assigned `textures/materials/plastic.png`. To fix this, scroll down to the "Color Map" input box, and change the value to the correct version. Then, scroll to the bottom, and hit `Load texture and shader`:

![image](https://github.com/user-attachments/assets/8c498714-0b1d-4043-af6b-8ec822f72585)

<hr>

![image](https://github.com/user-attachments/assets/cce4aa16-7a65-4b04-86b6-8ef51b244795)

<hr>

![image](https://github.com/user-attachments/assets/659d96a9-9337-4dec-8e61-14da64088a2a)

Now it looks like the default `plastic` material, but we want to apply a custom shader to it.

Scroll back up to the `Shader` input box, and enter in the file name of your shader, without the extension:

![image](https://github.com/user-attachments/assets/a00c40d6-3b18-4332-9fb7-7279fffdc90b)

Then, hit `Load texture and shader` again.

**If you feel like you're starting to get somewhere, be sure to hit the `Save` button at the very bottom of the Material Editor to save your work! Additionally, if you need to restart the application and have saved at some point, you can simply type in the name of the Material in the `Load Material` box and load it from there if it doesn't appear in the `Loaded materials` list.**

Now, if you scroll back up to the preview, you will see a magenta square:

![image](https://github.com/user-attachments/assets/d4fc4ed2-c78e-48a0-9ce4-492db5e8b33b)

This is because the shaders we have assigned to `awesome` aren't actually valid, and are, in fact, devoid of shader code.

## The Shader Code

To remedy this, collapse the Material Editor, and expand the Shader Pipelines window. Then, select your Pipeline from the list presented:

![image](https://github.com/user-attachments/assets/09ff828e-9a78-46ef-92c1-998b12d62769)

Assuming you have done everything correctly up to this point, the `Vertex Shader` and `Fragment Shader` fields should be populated, and `Geometry Shader` should simply be `<NOT_SPECIFIED>`.

First, let's write some Vertex Shader code. We can simply click on the hyperlink-esque text to open it in the built-in Text Editor:

![image](https://github.com/user-attachments/assets/00da6d45-e3c3-4221-a829-7b4da2347344)

![image](https://github.com/user-attachments/assets/34a55633-66c0-4fa5-9af3-c793df2a99ce)

Given this is meant to be a simple tutorial, we will not be integrating this completely with the Engine. Instead, we will take some shortcuts. Note that, this isn't a GLSL tutorial.

Copy the following code into the window, then hit `Save` in the `File` menu:

```
#version 460 core

layout (location = 0) in vec3 VertexPosition;
layout (location = 1) in vec3 VertexNormal;

uniform mat4 RenderMatrix;
uniform mat4 Transform;

out vec3 Frag_VertexNormal;

void main()
{
  vec4 worldPosition = Transform * vec4(VertexPosition, 1.f);
  Frag_VertexNormal = VertexNormal;
  
  gl_Position = RenderMatrix * worldPosition;
}
```

![image](https://github.com/user-attachments/assets/790e9334-9911-4afd-89e7-f59b115782db)

Next, the Fragment shader. Simply click the hyperlink captioned as `Fragment Shader` from the same Shader Pipelines menu, and it will open in the Text Editor. Then, copy in the following code, and `Save` once again:

```
#version 460 core

in vec3 Frag_VertexNormal;

out vec4 FragColor;

void main()
{
  vec3 colorTint = Frag_VertexNormal * .5f + .5f;
  FragColor = vec4(colorTint, 1.f);
}
```

Now, hit `Close` in the `File` menu to close the Text Editor.

At this point, we have valid shader code, but hold on, we need something to actually display it in the world! To do this, expand the Editor window:

![image](https://github.com/user-attachments/assets/804bfa9b-979d-4ede-9689-8e83cf0d0dd0)

Then, click on the `+` next to the `Workspace` item:

![image](https://github.com/user-attachments/assets/b30cd8aa-2334-4da9-ab29-abcea737122f)

From the new menu, select `Primitive` at the very bottom:

![image](https://github.com/user-attachments/assets/b8839237-59fc-4ecf-ab1c-51dff1a0a87b)

Then, in the Properties section, scroll down to `Material` and enter the name of our Material:

![image](https://github.com/user-attachments/assets/7306a02c-90e1-4a2e-9022-c58c2c2ad227)

Because we haven't reloaded our Shader Pipeline yet, all we have is a magenta square on our screen. To fix this, re-open the Pipelines window, and hit `Save & Reload`:

![image](https://github.com/user-attachments/assets/a25c8be7-a2a9-4b92-ba9a-39395dcafb8d)

You should now see a colored cube on screen. If you can't, try moving around with `W`, `A`, `S` and `D`.

![image](https://github.com/user-attachments/assets/e6414354-ccf0-4820-8cf2-150180db1548)

That concludes this tutorial.

***

## Troubleshooting

* **Cube is purple-and-black:** You have likely entered the wrong value into it's `Material` field
* **Purple square on screen/Cube not visible:** There is likely an error with the Shader Pipeline. Make sure you have:
    1. Saved your code in the Text Editor
    2. Clicked the `Save & Reload` button in the Pipelines window
    3. Copied the shader code correctly