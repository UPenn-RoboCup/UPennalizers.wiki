Communication between the robots is done through a wireless network. Periodically, throughout the game, each robot broadcasts a [[UDP | http://en.wikipedia.org/wiki/User_Datagram_Protocol]]  message that contains the state information for that particular robot. All the robots store the messages from their team members and use the information contained in them to determine their behavior. The information that is passed between the robots includes:

* Robot Pose _(x, y, &theta;)_
* Ball Pose _(x, y, t)_
* Role (Attacker/Defender/Support)
* Game State (Penalized or not)
* Time sent
* Time received

## Lua Serialization

We use serialized Lua data structures as the payload of the UDP packets. The _serialization.lua_ module provides the necessary functions for serializing and de-serializing the Lua data structures.




### Large Arrays

## UDP Communication

