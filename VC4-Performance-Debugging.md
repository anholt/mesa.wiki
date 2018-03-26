## Step 1: Known issues

The first tool to look at is running your application with the environment variable VC4_DEBUG=perf set. This will report debug information for many known causes of performance problems on the console. Not all of them will cause visible performance improvements when fixed, but it's a good first step to see what might going wrong.

## Step 2: CPU vs GPU

The primary question is figuring out whether the CPU is busy in your application, the CPU is busy in the GL driver, the GPU is waiting for the CPU, or the CPU is waiting for the GPU. Ideally, you get to the point where the CPU is waiting for the GPU infrequently but for a significant amount of time (however long it takes the GPU to draw a frame).

Start with top while your application is running. Is the CPU usage around 90%+? If so, then our performance analysis will be with sysprof. If it's not very high, is the GPU staying busy? We don't have a clean tool for this yet, but cat /debug/dri/0/v3d_regs could be useful. If CT0CA != CT0EA or CT1CA != CT1EA, that means that the GPU is currently busy processing some rendering job.

## sysprof for CPU usage

If the CPU is totally busy and the GPU isn't terribly busy, there is an excellent tool for debugging: sysprof. Install, run as root (so you can get system-wide profiling), hit play and later stop. The top-left area shows the flat profile sorted by total time of that symbol plus its descendants. The top few are generally uninteresting (main() and its descendants consuming a lot), but eventually you can get down to something interesting. Click it, and to the right you get the callchains to descendants -- where all that time actually went. On the other hand, the lower left shows callers -- double-clicking those selects that as the symbol to view, instead.

Note that you need debug symbols for the callgraphs in sysprof to work, which is where most of its value is. Most distributions offer debug symbol packages from their builds which can be installed separately, and sysprof will find them. I've found that on arm, the debug packages are not enough, and if someone could determine what is necessary for callgraphs in debugging, that would be really helpful.

## perf for CPU waits on GPU

If the CPU is not very busy and the GPU is not very busy, then we're probably ping-ponging between the two. Most cases of this would be noticed by `VC4_DEBUG=perf`, but not all. To see all cases where this happens, use the perf tool from the Linux kernel (note: unrelated to `VC4_DEBUG=perf`).

    sudo perf record -f -g -e vc4:vc4_wait_for_seqno_begin -c 1 openarena

If you want to see the whole system's stalls for a period of time (very useful!), use the -a flag instead of a particular command name. Just ^C when you're done capturing data.

At exit, you'll have perf.data in the current directory. You can print out the results with

    perf report | less

## Debugging for GPU fully busy

As of Linux kernel 4.17 (or linux-next until that is released) and Mesa 18.1 (or master until that is released), we now expose the hardware's performance counters in OpenGL.  Install apitrace, and trace your application with:

```
    apitrace trace <application>          # for GLX applications
    apitrace trace -a egl <application>   # for EGL applications
````

Once you've captured a trace, you can see what counters are available and replay it while looking while looking at some of those counters:

````
    apitrace replay <application>.trace --list-metrics

    apitrace replay <application>.trace --pdraw=GL_AMD_performance_monitor:QPU-total-clk-cycles-vertex-coord-shading
````

Multiple counters can be captured at once with commas separating them.  

Once you've found what draw calls are surprisingly expensive in one of the counters, you can work out which ones they were at the GL level by opening the trace up in qapitrace and using ^-G to jump to that call number and ^-L to look up the GL state at that call.
