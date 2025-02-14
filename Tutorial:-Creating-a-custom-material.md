In this tutorial, you will be instructed on how to create brand new Material the Engine can render with a custom Shader Pipeline.

## Setup
Firstly, you need to prepare your Development Environment, assuming it isn't already set-up.

* Open your `phoenix.conf` in the root directory (i.e., the directory that contains the `resources` subdirectory)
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

In order to create a new Pipeline, expand the "Shader Pipelines" widget.

![image](https://github.com/user-attachments/assets/d3294c2f-b642-44d3-9cd6-9420a9d5b25b)

Enter a memorable name into the "New Blank Pipeline" entry box, and hit "Create":

![image](https://github.com/user-attachments/assets/1bdad160-91c0-45a5-bb1d-497afd169f2a)

Select your new Pipeline from the list, and you will be presented with the following set of options:

![image](https://github.com/user-attachments/assets/79c9c006-b939-4880-8914-0fc6af94ae0f)

## The Shader Code

First, let's write some Vertex Shader code. Click on the hyperlink labelled "Vertex Shader" to open it in the built-in Text Editor:

![image](https://github.com/user-attachments/assets/847cf9ef-dce0-4346-89c0-94c23e75d403)

For demonstration purposes, let's use a custom vertex shader. From the `File` menu of the Text Editor, hit the `New` button:

![image](https://github.com/user-attachments/assets/06e0a956-e296-4b1f-961c-c56c507ed3ec)

Note that this is not supposed to be a GLSL or graphics programming tutorial. Copy the following code into the window:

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

Go back to the `File` menu, and hit `Save as`.

![image](https://github.com/user-attachments/assets/c3931288-9079-498d-ba48-c1db11cbdf5a)

In the opened File Dialog, ensure you are in the `resources/shaders` directory:

![image](https://github.com/user-attachments/assets/5756f769-5e56-462d-ac00-65a6c904096c)

Enter in something memorable as the file name in the input box at the bottom of the dialog, with the extension `.vert`, then hit `Open`:

![image](https://github.com/user-attachments/assets/ebb27047-7087-446d-8f8b-75dd2717f6cb)

Go back to the Shader Pipelines widget, and hit the `...` button next to the Vertex Shader hyperlink:

![image](https://github.com/user-attachments/assets/b3901146-3ac8-4a18-8bb0-8eb597912fae)

In the opened Dialog, find your newly-saved Vertex Shader, and double-click it, or hit `Open` with it selected:

![image](https://github.com/user-attachments/assets/ab1431e6-d6c7-4b6b-86f6-c52c1ce3f9d3)

Next, the Fragment shader. Click the `File` > `New` button from the Text Editor again, and copy in the following code:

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

Then, hit `Save as` again, saving it with `.frag` as the extension instead, and, again, remember to save it in the `resources/shaders` directory for organization.

![image](https://github.com/user-attachments/assets/663b3e6f-a417-4871-a713-060180f981f9)

Now, hit `Close` in the `File` menu to close the Text Editor. Go back to the Shader Pipelines window, hit the `...` next to the *Fragment* Shader hyperlink, and choose your new file:

![image](https://github.com/user-attachments/assets/0cbbe561-ddf0-4fbe-aaf7-bb55d6eafd98)

Then, scroll to the bottom of the Shader Pipelines widget, and hit `Save & Reload`:

![image](https://github.com/user-attachments/assets/4f7da951-5825-4b28-8b97-dd0dac738bde)

## The Material
A Material is simply a set of textures and a Shader Pipeline, that, at a high-level, describes how something looks in the Engine. To create a Material, we should use the "Materials" window:

![image](https://github.com/user-attachments/assets/0ccd4dbe-a112-4966-baa1-c5b9130297fa)

To create your Material, type the desired name into the box labelled "New blank material", and hit `Create`:

![image](https://github.com/user-attachments/assets/ecfc9b7c-fecf-4a25-b428-0c03c309e8b9)

Select your new Material from the "Loaded Materials" list:

![image](https://github.com/user-attachments/assets/7b04435f-e8a4-42ff-9a3b-f8b7464efdec)

Uh oh! Looks like the Material Editor has assigned an invalid default texture. Instead of `textures/materials/plastic.jpg`, it has assigned `textures/materials/plastic.png`. To fix this, scroll down to the "Color Map" input box, and change the value to the correct version. Then, scroll to the bottom, and hit `Save changes`:

![image](https://github.com/user-attachments/assets/8c498714-0b1d-4043-af6b-8ec822f72585)

<hr>

![image](https://github.com/user-attachments/assets/7df7b555-f5ea-4af1-9279-61dea4b0e41f)

<hr>

![image](https://github.com/user-attachments/assets/659d96a9-9337-4dec-8e61-14da64088a2a)

Now it looks like the default `plastic` material, but we want to apply a custom shader to it.

Scroll back up to the `Shader` input box, and enter in the file name of your shader, without the extension:

![image](https://github.com/user-attachments/assets/a00c40d6-3b18-4332-9fb7-7279fffdc90b)

Then, hit `Save changes` again.

Now, if you scroll back up to the preview, you will see a colored cube:

![image](https://github.com/user-attachments/assets/be40ba0c-a41f-4dd2-80fb-4fc2eef9a6a3)

At this point, we have a valid Material, but hold on, what if we want to actually display it in the world? To do this, expand the Editor window:

![image](https://github.com/user-attachments/assets/804bfa9b-979d-4ede-9689-8e83cf0d0dd0)

Then, click on the `+` next to the `Workspace` item:

![image](https://github.com/user-attachments/assets/b30cd8aa-2334-4da9-ab29-abcea737122f)

From the new menu, select `Primitive` at the very bottom:

![image](https://github.com/user-attachments/assets/b8839237-59fc-4ecf-ab1c-51dff1a0a87b)

Then, in the Properties section, scroll down to `Material` and enter the name of our Material:

![image](https://github.com/user-attachments/assets/7306a02c-90e1-4a2e-9022-c58c2c2ad227)



![image](https://github.com/user-attachments/assets/e6414354-ccf0-4820-8cf2-150180db1548)

![image](https://github.com/user-attachments/assets/b143bd55-7461-4047-a1af-2c4268d8ba51)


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