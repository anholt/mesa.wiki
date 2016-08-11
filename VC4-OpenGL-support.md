VC4 at the hardware level is a GLES 2.0 renderer.  However, along with GLES 2.0, the Mesa driver also exposes OpenGL 2.1, which is mostly correct but with a few caveats.

## 4-byte index buffers.

GLES2.0, and VC4, don't have GL_UNSIGNED_INT index buffers.  To support them in VC4, we create a shadow copy of your index buffer with the indices truncated to 2 bytes.  This is incorrect (and will assertion fail in debug builds of Mesa) if any of the indices were >65535.  To fix that, we would need to detect this case and rewrite the index buffer and vertex buffers to do a series of draws each with small indices and new vertex attrib bindings.

To avoid this problem, ensure that all index buffers are written using GL_UNSIGNED_SHORT, even at the cost of doing multiple draw calls with updated vertex attrib bindings.

## Occlusion queries

The VC4 hardware has no support for occlusion queries.   GL 2.0 requires that you support the occlusion queries extension, but you can report 0 from glGetQueryiv(GL_SAMPLES_PASSED, GL_QUERY_COUNTER_BITS).  This is absurd, but it's how OpenGL handles "we want the functions to be present everywhere, but we want it to be optional for hardware to support it.  Sadly, gallium doesn't yet allow the driver to [report 0 query bits](https://github.com/anholt/mesa/issues/10).

## Primitive mode

VC4 doesn't support reducing triangles/quads/polygons to lines and points like desktop GL.  If front/back mode matched, we could rewrite the index buffer to the new primitive type, but we don't.  If front/back mode don't match, we would need to run the vertex shader in software, classify the prims, write new index buffers, and emit (possibly many) new draw calls to rasterize the new prims in the same order.

## DDX/DDY

There is no simple DDX/DDY support at the hardware level.  There may be the ability to do this with the MUL rotate hardware.  Progress at [this bug](https://github.com/anholt/mesa/issues/12)
