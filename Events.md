## Receiving Events
The events system in GameBasics is simple yet powerful. Any class that extends either [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java) or [ScreenBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/ScreenBase.java) can implement a `receiveEvent()` method. The arguments passed in to this method are a varargs array of Strings.

## Sending Events
`Events.sendEvent()` takes in a few parameters. The first is the [GameBase](https://github.com/ThatBlockyPenguin/GameBasics/blob/master/core/src/main/java/com/blockypenguin/gamebasicslib/base/GameBase.java) instance to send the event to.


The second is the event type. This can either be `Events.EventType.SCREEN`, `Events.EventType.GAME`, or `Events.EventType.BOTH`. An event of type `SCREEN` will be sent to whichever screen is currently active in the provided instance, if any. An event of type `GAME` will be sent directly to the provided instance. An event of type `BOTH` will be sent to both the game instance and the active screen, if any.


The third is the `data`. This is a varargs array of strings that will be received by the target. It's good practice to use the first string (`data[0]`) as an event *name*, and treat the rest like parameters.