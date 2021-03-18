In GameBasics, there are two "Base" classes. These are [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java) and [ScreenBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/ScreenBase.java).

Together, they provide extra functionality for your LibGDX game. Here are the utilities provided:

- Minimum window size
- Singleton main classes
- Automatic screen clearing (of any colour)
- `preRender()` and `postRender()` methods for running logic before and after rendering
- A simple yet smart events system

## How to use:

Instead of your main class extending ApplicationAdapter or Game, or implementing ApplicationListener, extend [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java) for the full effect of GameBasics. 
<br>
For more information on [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java), check [here](https://github.com/ThatBlockyPenguin/GameBasics/wiki/GameBase).

If you choose to use [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java), regular Screens won't work with your game, you'll need to have your screens extend [ScreenBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/ScreenBase.java).
<br>
For more information on [ScreenBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/ScreenBase.java), check [here](https://github.com/ThatBlockyPenguin/GameBasics/wiki/ScreenBase).