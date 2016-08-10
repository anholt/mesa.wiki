## Where to report bugs

VC4 rendering bugs go to the github [issues](https://github.com/anholt/mesa/issues/) page.

## Bad rendering bug reports

By far the easiest way to communicate bug reports for rendering problems is to take an [apitrace](http://apitrace.github.io/).  This passes exactly the drawing you saw to the developer, without the developer needing to download and build the application and replicate whatever steps you took to produce the problem.

## GPU hang bug reports.

For these, if you can get an apitrace that produces the problem, that's still the best.

If the problem takes a long time to reproduce or you can't capture it in a trace, describing how to reproduce and including a gpu hang dump would be the most useful.  Install [vc4-gpu-tools](https://github.com/anholt/vc4-gpu-tools/) and use `vc4_dump_hang_state my-app.hang`.  Sometimes the hang file will provide useful information.

