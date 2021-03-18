In GameBasics, there are two "Base" classes. These are [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java) and [ScreenBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/ScreenBase.java).

Together, they provide extra functionality for your LibGDX game. Here are the utilities provided:

- Minimum window size
- Singleton main classes, with a `getInstance()` method
- Automatic screen clearing (of any colour)
- `preRender()` and `postRender()` methods for running logic before and after rendering
- A simple yet powerful events system
- Automatic disposing of screens when `hide()` is called (or not, if that's what you'd rather).

## How to use:

Instead of your main class extending ApplicationAdapter or Game, or implementing ApplicationListener, have it extend [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java).


If you choose to use [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java), regular Screens won't work with your game, you'll need to have your screens extend [ScreenBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/ScreenBase.java).