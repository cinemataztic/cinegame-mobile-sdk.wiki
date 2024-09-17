# BroadcastMessage

This component allows the game creator to invoke a method with one parameter (argument) on a number of child GameObjects at the same time. Unlike the standard [BroadcastMessage](https://docs.unity3d.com/ScriptReference/Component.BroadcastMessage.html) method on Unity Components, this component will not log an error if there are no active receivers, and it can be triggered remotely from the game host.
The parameter (argument) can be a string constant, a dynamic string or any Object.
