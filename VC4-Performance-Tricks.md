## A brief overview of tiled rendering

VC4 is a tiled renderer, chopping the screen into 64x64 (non-MSAA) or 32x32 (MSAA) tiles and rendering the scene per tile.  Rasterization looks like:

- (CPU) Allocate space to store a list of draw commands per tile
- (CPU) Set up a command list per tile that does:
  - Either load the current tile's color buffer from memory, or clear it.
  - Either load the current tile's depth buffer from memory, or clear it.
  - Branch into the draw list for the tile
  - Store the depth buffer if anybody might read it.
  - Store the color buffer if anybody might read it.
- (GPU) Initialize the per-tile draw call lists to empty.
- (GPU) Run all draw calls collecting vertex data
- (GPU) For each tile covered by a draw call's primitive.
  - Emit state packets to the list to update it to the current draw call's state.
  - Emit a primitive description into the tile's draw call list.

Tiled rendering avoids the need for large render target caches, at the expense of increasing the cost of vertex processing.  Unlike some tiled renderers, VC4 has no non-tiled rendering mode.

## Reducing memory bandwidth by clearing.

Even if your drawing is going to cover the entire render target, it's more efficient for VC4 if you emit a glClear() of the color and depth buffers.  This means we can skip the load of the previous state from memory, in favor of a cheap GPU-side memset() of the tile buffer before we start running the draw calls.

## Reducing memory bandwidth with scissoring.

If all draw calls for the frame are with a glScissor() to only part of the screen, then we can skip setting up the tiles for that area, which means a little less memory used setting up the empty bins, and a lot less memory used loading/storing the unchanged tiles.

## Reducing memory bandwidth with glInvalidateFramebuffer().

If we don't know who might use the contents of the framebuffer's depth or color in the future, then we have to store it for later.  If you use glInvalidateFramebuffer() before accessing the results of your rendering, then we can skip the store of the depth or color buffer.  **Note** that this is [unimplemented](https://github.com/anholt/mesa/issues/20).

## Avoid non-constant GLSL array indexing

In VC4 the only non-constant-index array access supported in hardware is uniforms.  For everything else (inputs, outputs, temporaries), we have to lower them to an IF ladder like:

    if (index == 0)
         return array[0]
    else if (index == 1)
        return array[1]
    etc.

This is very expensive as we probably have to execute every branch of every IF statement due to it being a SIMD machine.  So, it is recommended (if you can) to avoid non-uniform non-constant array indexing.

Note that if you do variable indexing within a bounded loop that Mesa can unroll, that can actually count as constant indexing.


## Increasing GPU memory

### Increase CMA pool size
The memory for the VC4 driver is allocated from the standard Linux cma pool. The size of this pool defaults to 64 MB, to increase this, pass an additional parameter on the kernel command line:

Edit `cmdline.txt` to include

    cma=256M@256M

`cmdline.txt` is a single line with whitespace separated parameters.

The first value is the size of the pool and the second parameter is the start address of the pool. The pool size can be increased further, but it must fit into the memory, so size + start address must be below 1024M (Pi 2, 3, 3+) or 512M (Pi B, B+, Zero, Zero W). Also this reduces the memory available to Linux.

### Decrease firmware memory
The firmware allocates a fixed chunk of memory before booting Linux. If firmware functions are not required, this amount can be reduced.

In `config.txt` edit `gpu_mem` to 16, if you do not need video decoding, edit `gpu_mem` to 64 if you need video decoding.
