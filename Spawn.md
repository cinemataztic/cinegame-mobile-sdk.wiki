# Spawn

Spawn a specific prefab via UnityEvents (can be remotely triggered with RemoteControl). 

Instances with a Rigidbody can optionally be applied an initial velocity/impulse which can be slightly randomized to create rotational energy.

If triggered remotely, the instance can be insert-sorted inside the parent container. This enables the game host to eg create a sorted list on the client. If the object message from the remote host contains other key-value pairs, those key-value pairs are immediately replicated to the child Components, enabling the host to spawn a list entry with specific text, textures, values etc. This way you can for instance create a replicated highscore list.
