The parsing and animation modules are designed such that it is straightforward to use them in combination with other 3D rendering engines. This involves the following steps:
 * [[Extending the RenderingState class]]
 * [[Implementing the IRenderer3D interface to render a frame given a RenderingState object|Implementing the IRenderer3D interface]]
 * [[Defining one’s own keywords for the animation text|Defining keywords for the animation]]
 * [[Implementing a keyword factory class]]
 * [[Writing a class, e.g. an ImageJ plugin, that serves as the extension’s entry point|Writing the entry point]]
