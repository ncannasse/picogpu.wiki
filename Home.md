# Pico GPU

Pico GPU is a 300KB memory GPU intended to learn, experiment and have fun with shaders. It is perfect to easily create small demos or games involving 3D rendering.

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/252542a2-fb4d-48bd-a4f9-e15ec9916a24" />

# Specifications

Pico GPU specification are:
- 640x480 resolution at 60FPS, with 24 bit depth and 8 bit stencil
- 300KB gpu memory to load your textures, buffers, code and shaders
- 4 channels Mono 32 bit sound synthesis at 48 KHz (using GPU shaders)
- complete support for vertex & fragment buffers
- support blending, culling, depth, stencil, color mask, clipping
- support render targets and instancing
- maths matrix, vector, quaternion support
- save & load as a 640x480 PNG screenshot that contains all your data
- share your apps with the community!

# Introduction

In order to get started with Pico GPU, let's explain the main interface elements first (see picture above);

- **Code**: this allows you to edit your CPU code. The CPU code is run once when you start your app, then the `update()` function is called every frame. The CPU code will execute GPU draw calls in order to display things on screen.
- **Render** : in the top right of the window, you can see your app being rendered. The app will restart when you change the code, a shader, the memory, etc.
- **Log** : at the bottom right of the window, you can log what you want using the `trace()` command in your CPU code.
- **Shaders** : in this section, you can edit your different shaders. You can have up to 16 different shaders, and they can be referenced by number in your CPU code when using `setShader()` or `setShaders()` functions. Pico GPU uses runtime shader assembling you can actually have more than 16 shaders by combining different shaders when performing a draw. See *Shaders* section below for more details.
- **Memory** : your Pico GPU can use up to 300KB of memory. You can have up to 16 different memory buffers to store textures, vertex or index buffers, but also render targets or depth textures. See *Memory* section below for more details.
- **Samples** : Pico GPU comes with some samples that you can edit and modify freely to experiment with shaders.
- **Run** : you can press `F5` to run your app at any time, it will start immediately. Use `Esc` to exit and return to edit mode. Using Ctrl+F5 can start it in fullscreen (if run with HashLink).
- **Save/Load** : you can load & save your app as a PNG file that will contain all your app source data. If you want to Save as a new file you can hold Ctrl when clicking Save. You can also use Ctrl+S at any time to save your app.

# Code

The code input follows the [Haxe](https://haxe.org) syntax and is run using the [HScript](https://github.com/HaxeFoundation/hscript) interpreter.

### Syntax

You can read a complete syntax guide in [haxe manual](https://haxe.org/manual/expression.html), but if you are familiar with C or Javascript, this should be pretty straightforward.

Please note that PicoGPU code is type checked, so you will get an error if you use an invalid identifier or make type errors additionally to syntax errors. The errors are displayed in real time as you type, so no need for compilation.

### Execution

When something is modified, the PicoGPU code will get executed. Then every frame the `update()` function will be called, so you can display one frame. Here's a small example that will simply clear the screen every frame:

```
var time = 0.;
function update() {
    time += 1/60;
    clear(vec4(time%1));
}
```

### Drawing

In order to draw things on screen, you need to do the following:
- configure your draw call with functions such as `cull()`
- select your shaders using `selectShader` or `selectShaders`. See *Shaders* section below for more details. 
- set the shader parameters with `setParam` and `setGlobal`
- set the camera with `setCamera`
- perform one or several draw calls with `draw()` or `drawInstance()` using one or several buffers that contains your GPU data.

### API

In order to know what are the functions you can use, you have access to the following:
- all methods that are part of the `PicoApi` class can be accessed globally. See list [here](#code-api)
- The `Key`, `Blend`, `Compare`, `Stencil` and `Math` classes are also globally accessible
- The `trace()` function can add something to the log, for debugging purposes.

### Screenshot

When saving, the `function screenshot() {}` function will be called instead of `update()` if it exists, allowing you to display a custom screen that will be used for your save PNG.

# Code API

This is a complete list of the available API functions:

### Memory

- `loadBuffer(index:Int):Buffer` : Load the memory buffer at the given Memory index [0-15].
- `loadTexture(index:Int):Texture` : Load the texture from the memory buffer at the given Memory index.
- `loadStorage(name:String):Buffer` : Load a 256 bytes persistent storage buffer with the given unique name. This can be used to save your game progression. The buffer will be saved on the local browser/computer for all apps and can be read or written by other apps so make sure to have a unique specific name such as `author(game-name)`.

### Shaders

- `setShader(index:Int) : Void` : set the current shader used for drawing. The index is [0-15], one of the 16 shaders defined for your program.
- `setShaders(shaders:Array<Int>) : Void` : set the current shaders a combination of several shaders. This can be used to separate vertex & fragment shaders, or add special effects that only affect some intermediary calculus.
- `setParam(name:String,value:*) : Void` : set the parameter for current shader(s) that was set with `setShader`. Parameters are declared in shaders with `@param` and served as configuring the shader. The value can be an Int, Float, Vector, Matrix, Texture, Buffer, etc. It must match the shader declaration type or an error might occur when drawing. It is not possible to set a sound shader parameter, so use setGlobal instead.
- `setGlobal(name:String,value:*) : Void` : this is similar to shader parameters except that globals are shared among all shaders and must be declared in shaders with `@global`.
- `setCamera(m:Matrix,?fovY=25.0) : Void` : this will set the global `cameraViewProj` with a correct perspective matrix with given vertical field of view angle (`fovY`). The `m` matrix gives the camera position and rotation. This is an utility function and you can directly set the `cameraViewProj` yourself.

### Drawing


# Memory

PicoGPU allows to create up to 16 cpu-gpu data banks, with up to 300KB of total memory.
These data banks can be used:
- as CPU memory, they can be read and written
- as GPU memory, for representing a vertex or index buffer
- as GPU memory, for representing a texture

<img width="646" height="495" alt="image" src="https://github.com/user-attachments/assets/09f23286-d455-4bfa-aae9-ad3459085e76" />

There are several types of data banks:
- **Undef** is empty data bank that can be initialized
- **I32** contains an array of 32 bit integer values.
- **F32** contains an array of 32 bit float values.
- **Texture** is a reference to texture pixels, additionally to a width,height and pixel format.

You can initialize a memory bank by switching its type. Click on the **Undef** (or other type) button and select the type you want. You can also select **Import** in order to import either a WAV file (which will be converted to a 48Khz F32 buffer) or any binary file (which will be kept as raw **I32** bytes).

In **I32** and **F32** mode, there are two possible syntax: either `[1,-1,0,4...]` with one number per element or `[0][256]` for an array of 256 elements all initialized with 0. If you are using one number per element, you can adjust the display stride (number of elements per line) with the `+` and `-` buttons.

The **Size** is the amount of memory for this bank. It will be 4 bytes per array element or texture pixel.

### Loading Memory

You can load your memory bank in code using `loadMemory(index)` with index being 0 to 15 slot index of your memory bank.
Once a memory bank is loaded, you can read/write it with CPU code `setI32/setF32` and other methods. You can then convert the memory bank to a texture using `bank.getTexture()`, or use the shortcut `loadTexture(index)` which is similar to `loadMemory(index).getTexture()`.

### Memory buffers

When drawing, your buffer memory layout must match your shader input. So if you have two inputs `@input var pos : Vec3` and `@input var uv : Vec2` then you need to have 5 float32 per pertex, in the order declared in your shader. For index buffers, it's one I32 per index.

# Shaders

TBC

# Sound

In order to synthetize sound & musics, you have a single function that allows you to assign a shader to one of the four sound channels:
`setChannel(0,1)` will assign the shader 1 to the sound channel 0.

The shader will then need to generate some data by writing the `sound` variable with a value between -1 and 1.

Here's a very simple single-note 440Hz sound shader:

```haxe
var time : Float;
var sound : Float;
function fragment() {
    var t = time * 440;
    sound = sin(t.fract() * 2 * PI);
}
```

### Playing notes

And here's a more complex one playing several notes:

```haxe
var time : Float;
var sound : Float;

// the partition (3 notes)
var notes = [0,1,2,2,0,1,2,2,0,2,1,0,1,2];
// the frequency of each note
var freq = [440,349,293];
// the number of notes played per second
var bpm = 4;

function fragment() {
	var n = notes[int(time*bpm)%notes.length];
	var t = freq[n] * time;
	sound = sin(t.fract() * PI * 2);
}
```

You can try this sample by loading the **Sound** sample.

Or if you prefer a more old 8-bit style square wave:

```haxe
sound = step(0.5,t.fract());
```

### Playing custom sounds

In order to play WAV sounds, you must first import them into a Memory Buffer. Use the Memory **Import** function to convert the WAV into the corresponding 32 bit F32 buffer. Then you can read this buffer in your shader to output it into the sound channel. An example of this can be found in the `Sound` Sample.
