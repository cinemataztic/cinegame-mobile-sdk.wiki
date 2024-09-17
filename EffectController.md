# EffectController

This takes an array of single-shot effect prefabs ([ParticleSystem](https://docs.unity3d.com/2021.3/Documentation/Manual/class-ParticleSystem.html) or [Animator](https://docs.unity3d.com/2021.3/Documentation/Manual/class-Animator.html)) and instantiates them in a deactivated state until an effect is needed (for high performance). The lifetime cycle is automatically managed by reading the duration of the ParticleSystem or the Animator main state.

You can now invoke the Spawn method with a world location (Vector3, source Component or GameObject) and the effect will be played at that location. If multiple prefabs are referenced then a random effect will be chosen to play at the specified location.
