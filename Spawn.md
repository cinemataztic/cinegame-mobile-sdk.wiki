Spawn a specific prefab via UnityEvents (can be remotely triggered with RemoteControl). 
_NOTE: In v2.1.0, you can now specify an array of prefabs to choose randomly from. You can also change the prefab at runtime_

Instances with a Rigidbody can optionally be applied an initial velocity/impulse which can be slightly randomized to create rotational energy.

If triggered remotely, the instance can be named and insert-sorted inside the parent container, like so:
```
{
    "highscore": "Entry_1",
}
```
Until Mobile SDK v1.4.0, you could only spawn one instance per message. Now you can spawn several instances in one go by sending a comma-separated list, like so:
```
{
    "highscore": "Entry_1,Entry_2,Entry_3"
}
```
If the instance name ends in a `_[integer]`, the instance is insert-sorted in the child list.

If you don't care about naming instances, this will create three default named instances of the prefab referenced in a Spawn component with Key=`spawnInstances`:
```
{
    "spawnInstances": ",,"
}
```

Starting from Mobile SDK v1.4.0, the instance name can later be used to identify the instance and replicate properties into it. This enables the game host to eg create a sorted list on the client.

The instance is initialized and updated remotely by sending an `_instance` object property to the mobile client like this:
```
{
    "_instance": {
        "_name": "SpawnedInstance",
        "firstname": "Patrick"
    }
}
```
- or multiple instances in an array like this:
```
{
    "_instances": [{
        "_name": "SpawnedInstance_1",
        "firstname": "Patrick"
    }, {
        "_name": "SpawnedInstance_2",
        "firstname": "Bo"
    }]
}
```

The `_name` property is reserved for identifying the instance by name. The rest of the properties are replicated within the instance just like normal properties are in a loaded scene.

If there are several Spawn components loaded at once, you can identify which one you want to send instance properties to by using the reserved property "_spawn", like this:
```
{
    "_spawn": "Highscore",
    "_instance": {
        "_name": "Entry_1",
        "firstname": "Patrick"
    }
}
```
This will make sure that only the Spawn component with the remote Key "Highscore" will receive this entire message.
