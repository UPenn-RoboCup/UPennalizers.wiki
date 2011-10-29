Communication between the robots is done through a wireless network. Periodically, throughout the game, each robot broadcasts a [[UDP | http://en.wikipedia.org/wiki/User_Datagram_Protocol]]  message that contains the state information for that particular robot. All the robots store the messages from their team members and use the information contained in them to determine their behavior. The information that is passed between the robots includes:

* Robot Pose (_x_, _y_, _&theta;_)
* Ball Pose (_x_, _y_, _t_)
* Role (Attacker/Defender/Support)
* Game State (Penalized or not)
* Time sent
* Time received

