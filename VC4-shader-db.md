Many Mesa commits to VC4 will mention shader-db.  Mesa developers use a shader-db to ensure that compiler work doesn't regress code generation quality.

While most Mesa developers use the original [shader-db](https://cgit.freedesktop.org/mesa/shader-db/), for VC4 I built a [new one](https://cgit.freedesktop.org/~anholt/shader-db-2/) based on [apitraces](http://apitrace.github.io/).  VC4 has a lot of state-dependent shader code emitted (like blending or vertex attribute format handling), and just compiling the user shaders would miss out on a lot of optimization we care about.

## Setup

Unfortunately, it's hard to distribute the apitraces necessary for the project due to copyright issues.  So, each developer needs to take traces of interesting applications and place them in a traces/ directory.

## Usage

    ./run.py > before
    (cd ../mesa && make install)
    ./run.py > after
    ./report.py before after