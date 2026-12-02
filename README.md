# Ariadne

When you are tasked with a project build that is as complex as Daedalus's impossible to solve maze, modern Ariadne hands you a piece of chalk to draw arrows with.

Ariadne is a directed graph based build tool, written in Java. Its graph definition is a Java program: nodes carry their dependencies and the functions that build them, and the tool descends the graph by file modification date. The graph library and its traversal machines are in place; the build tool itself is not yet written. `document/introduction_Ariadne.html` describes the design and the status.

## Building

Ariadne is a project on the Harmony skeleton. After cloning, build the work product in the developer role:

```
> cd Ariadne
> ./setup developer
> build "*"
> promote write
> exit
```

This puts the library at `consumer/Java/Ariadne.jar`. It needs a JDK; see `shared/project-dependency/Java.org`. The unit tests also need Mosaic; see `shared/project-dependency/Mosaic.init`.

To run the regression tests:

```
> ./setup tester
> test_all run
```

## Viewing the Documentation

The documents are HTML written against the RT-Style library. With nothing set up, a document loads RT-Style from https://style.ReasoningTechnology.com, so it formats whenever the machine is online.

To read offline, or against a local copy of RT-Style, put a built RT-Style project on the machine and open its consumer/Manuscript/setup.html once in Chrome, from disk. Chrome then loads RT-Style from that copy for every local document.

Start with `document/introduction_Ariadne.html`.
