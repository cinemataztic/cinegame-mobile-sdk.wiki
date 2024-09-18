# Follow

Follow another game object given a “threshold area” to stay inside. Can be used eg to create a very dynamic third person camera following an avatar.

You define an inner and an outer box for the Follow Component. If the object that is being followed moves out of the inner and into the outer box area, the Follow Component will accelerate towards it. The object that is being followed will never leave the outer box.