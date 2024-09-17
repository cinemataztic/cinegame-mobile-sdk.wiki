# AssetLoader

Allows a child GameObject to be lazy-loaded in the background and instantiated at the original location when loaded. This optimizes download times and ensures that only a minimal amount of needed graphics is downloaded at any time. It also enables the game to start quickly while graphics that are needed later in the game can be loaded in the background. For instance, you could quickly load a menu overlay or subsection of a scene while offscreen, detailed 3D objects are loaded in the background.
