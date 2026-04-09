In this tutorial, you will be instructed on how to create brand new Material the Engine can render with a custom Shader Pipeline.

## The Shader Pipeline
From here on out, a "Shader Pipeline" will simply refer to a linking of 2 or 3 specific shaders: The Vertex and Fragment shader, and optionally, the Geometry shader. For the purposes of this tutorial, the Geometry shader will not be used. The Vertex and Fragment shader are *always* required for a valid Shader Pipeline. Pipelines are stored in the `resources/shaders` directory, as `.shp` JSON files.

In order to create a new Pipeline, open the "Shaders" tool in your "Tools" tab:

<img alt="Tools tab" src="https://github.com/user-attachments/assets/69f2411b-7c23-4c2c-9e8f-e33d041c8c8b" />

<br>

<img alt="Shaders tool" src="https://github.com/user-attachments/assets/a1aa59a4-5d52-46d5-95f3-34b68ec8f50e" />

Enter a memorable name into the "New Blank Pipeline" entry box, and hit "Create":

![Creating a new shader](https://github.com/user-attachments/assets/1bdad160-91c0-45a5-bb1d-497afd169f2a)

Select your new Pipeline from the list, and you will be presented with the following set of options:

![Default shader configuration](https://github.com/user-attachments/assets/79c9c006-b939-4880-8914-0fc6af94ae0f)

## The Shader Code

First, let's write some Vertex Shader code. Before that, we need to create a new vertex shader. Click on the `Scripts` tab in the Explorer window on the right of your screen:

<img alt="Scripts tab" src="https://github.com/user-attachments/assets/cd405a06-64ef-4eac-98f7-dffc986a6c73" />

Right-click on the empty space, and click "Focus parent". Then, create your vertex and fragment shaders files in the `shaders` directory, I will name mine `awesome.vert` and `awesome.frag` respectively:

<img alt="Shader files" src="https://github.com/user-attachments/assets/0aa5f8cb-cb4f-4237-ba64-72ef1411962a" />

Double-click your vertex shader file to open it in the built-in Text Editor, and copy the following code into the window:

```glsl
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

<img alt="Vertex shader code" src="https://github.com/user-attachments/assets/e8972203-4a98-412e-bfc8-84c55c671f00" />

Now, double-click your fragment shader and copy the following code into it:

```glsl
#version 460 core

in vec3 Frag_VertexNormal;

out vec4 FragColor;

void main()
{
  vec3 colorTint = Frag_VertexNormal * .5f + .5f;
  FragColor = vec4(colorTint, 1.f);
}
```

<img alt="Fragment shader code" src="https://github.com/user-attachments/assets/b14f31ba-296a-47be-ad7d-eadd83100610" />

Go back to the Shader Pipelines widget, and hit the `...` button next to the Vertex Shader hyperlink:

![Select file](https://github.com/user-attachments/assets/b3901146-3ac8-4a18-8bb0-8eb597912fae)

In the opened Dialog, find and select your newly-created Vertex Shader. Do the same for the fragment shader:

<img alt="Shader configuration" src="https://github.com/user-attachments/assets/2d386637-2aec-478a-b159-9de63581b5cf" />

Then, scroll to the bottom of the Shader Pipelines widget, and `Save & Reload`.

## The Material
A Material is simply a set of textures and a Shader Pipeline, that, at a high-level, describes how something looks in the Engine. To create a Material, we should use the "Materials" window:

![Materials tool](https://github.com/user-attachments/assets/0ccd4dbe-a112-4966-baa1-c5b9130297fa)

To create your Material, type the desired name into the box labelled "New blank material", and hit `Create`. Then, select your new Material from the "Loaded Materials" list.

![Material configuration with purple-and-black checkerboard cube](https://github.com/user-attachments/assets/7b04435f-e8a4-42ff-9a3b-f8b7464efdec)

Uh oh! Looks like the Material Editor has assigned an invalid default texture. Instead of `textures/materials/plastic.jpg`, it has assigned `textures/materials/plastic.png`. To fix this, scroll down to the "Color Map" input box, and change the value to the correct version. Then, scroll to the bottom, and `Save changes`:

![Change file](https://github.com/user-attachments/assets/8c498714-0b1d-4043-af6b-8ec822f72585)

<hr>

![Save changes](https://github.com/user-attachments/assets/7df7b555-f5ea-4af1-9279-61dea4b0e41f)

<hr>

![Fixed cube view, no checkerboard](https://github.com/user-attachments/assets/659d96a9-9337-4dec-8e61-14da64088a2a)

Now it looks like the default `plastic` material, but we want to apply a custom shader to it.

Scroll back up to the `Shader` input box, and enter in the file name of your shader, without the extension:

![Changing shader](https://github.com/user-attachments/assets/a00c40d6-3b18-4332-9fb7-7279fffdc90b)

Then, hit `Save changes` again.

Now, if you scroll back up to the preview, you will see a colored cube:

![Colored cube](https://github.com/user-attachments/assets/be40ba0c-a41f-4dd2-80fb-4fc2eef9a6a3)

At this point, we have a valid Material, but hold on, what if we want to actually display it in the world? To do this, expand the Explorer window:

<img alt="Explorer tool" src="https://github.com/user-attachments/assets/b87d80cd-7d09-40aa-b3cf-c06eb0d586e5" />

Then, click on the `+` next to the `Workspace` item:

![Inserting object into Workspace](https://github.com/user-attachments/assets/b30cd8aa-2334-4da9-ab29-abcea737122f)

From the new menu, select `Mesh` at the very top:

![Selecting Mesh as inserted object](https://github.com/user-attachments/assets/ffa1b33d-a4b6-40cd-909c-ffc6da7dd490)

Then, in the Properties section, scroll down to `Material` and use the `...` dropdown to select your material from the list:

<img alt="Material selector" src="https://github.com/user-attachments/assets/0a040798-cb54-4694-bde2-7b89d2db3bfb" />

![Colored cube in world](https://github.com/user-attachments/assets/e6414354-ccf0-4820-8cf2-150180db1548)

![Colored cube in world, different angle](https://github.com/user-attachments/assets/b143bd55-7461-4047-a1af-2c4268d8ba51)

That concludes this tutorial.

***

## Troubleshooting

* **Cube is purple-and-black:** You have likely entered the wrong value into it's `Material` field
* **Purple square in main viewport/Cube not visible:** There is likely an error with the Shader Pipeline. Make sure you have:
    1. Saved your code in the Text Editor
    2. Clicked the `Save & Reload` button in the Pipelines window
    3. Copied the shader code correctly

If you see an error such as:

```
[ERRR]: Error while linking shader program 'awesome':
Link info
---------
error: "Frag_CameraPosition" not declared as an output from the previous stage
```

, try `Save & Reload` in the Pipelines window a second time.