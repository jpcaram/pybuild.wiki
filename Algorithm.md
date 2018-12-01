# General Concept

The diagram below is representative of most "build" situations.

![alg1](https://github.com/jpcaram/pybuild/blob/master/doc/alg1.png)

A, B, C and D are some sort of "object" or "product" or "action". Some have requirements. A requires C, and B requires both C and D. Contrary to a linear script, a build tool aims at efficiently satisfying requirement, avoiding duplication. For example if we want to "build" A and B, C should only be built once. Since C is built for A, it does not need to be re-built for B. Furthermore, the tool must keep track of the status of each object to avoid re-building if the object is "up to date".

Assuming none of the 4 "objects" exist, the build sequence for A and B should proceed like this:

* Build C
* Build A
* Build D
* Build B

This happens following this logic:

    attempt to build A
        A requires C -> attempt to build C
            C does not require anything -> build C
        build A
    attempt to build B
        B requires C -> Attempt to build C
            C is up to date, no need to build C
        B requires D -> attempt to build D
            D does not require anything -> build D
        build A

# Dependencies

GNU Make (the father of build tools) has a very narrow definition for what is being built and what is a requirement or "dependency": Everything being built is a file, and all that could be needed for a given file is other files. In the diagram in General Concept, A, B, C and D would be files. The definition of "up to date" for a given file is if the date on the file is newer than the date on the required files.

We want remove these constraints such that the user can provide arbitrary definitions. Consider the diagram below where A, B and C are "tasks". Tasks can have "targets", which are the result or outcome of running a task, and they can have "dependencies", which specify requirements. 

![alg2](https://github.com/jpcaram/pybuild/blob/master/doc/alg2.png)

Targets and requirements link tasks together. In the diagram, A requires or depends on p. Since B produces p, then we say task A requires task B. Furthermore, it is specified that A requires C directly.

Since now targets and dependencies can be anything, we need the ability and freedom to specify the definition of "up to date" for targets, dependencies and tasks. The user can simply define a function or method that returns True if it satisfies any arbitrary set of conditions.