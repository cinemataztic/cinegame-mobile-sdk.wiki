# GetTransformProperty

Can be used to extract a property from a GameObject’s transform and invoke a method with this property as parameter. This can eg be used to set a [NavMeshAgent ](https://docs.unity3d.com/ScriptReference/AI.NavMeshAgent.html)destination to the world position of a given GameObject.

Properties which can be extracted are:
* World position
* World rotation
* Linear world speed (world units per second)
* Angular world speed (degrees per second)