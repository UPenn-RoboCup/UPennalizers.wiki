Communication between the robots is done through a wireless network. Periodically, throughout the game, each robot broadcasts a [[UDP | http://en.wikipedia.org/wiki/User_Datagram_Protocol]]  message that contains the state information for that particular robot. All the robots store the messages from their team members and use the information contained in them to determine their behavior. The information that is passed between the robots includes:

* Robot Pose _(x, y, &theta;)_
* Ball Pose _(x, y, t)_
* Role (Attacker/Defender/Support)
* Game State (Penalized or not)
* Time Sent
* Time Received

## Lua Serialization

We use serialized Lua data structures as the payload of the UDP packets. The _serialization.lua_ module provides the necessary functions for serializing and de-serializing the Lua data structures. Because Lua is an interpreted language serialization becomes pretty simple. All that needs to be done is format the data into a code string that can be evaluated into the original data structure. For the basic Lua data types this is fairly simple and we provide a function that will accomplish this.

The following example will show how you can use _serialization.serialize_ and _serialization.deserialize_ to serialize and de-serialize basic Lua tables respectively.

```lua
> require('serialization')
>
> -- create a test structure
> testTable = {pose={x=2, y=4, a=math.pi}, s='this is a string', v={0,1,2,3}};
> for k,v in pairs(testTable) do print(k,v) end
s	this is a string
pose	table: 0x96b6b50
v	table: 0x96b6b28
> for k,v in pairs(testTable.pose) do print(k,v) end
y	4
x	2
a	3.1415926535898
> for k,v in pairs(testTable.v) do print(k,v) end
1	0
2	1
3	2
4	3
>
> -- serialize the table
> s = serialization.serialize(testTable);
> print(s)
{["s"]="this is a string",["pose"]={["y"]=4,["x"]=2,["a"]=3.1415926535898,},["v"]={[1]=0,[2]=1,[3]=2,[4]=3,},}
> 
> -- de-serialize the table
> deserializedTable = serialization.deserialize(s);
> for k,v in pairs(deserializedTable) do print(k,v) end
pose	table: 0x96a4568
s	this is a string
v	table: 0x969f430
> for k,v in pairs(deserializedTable.pose) do print(k,v) end
y	4
x	2
a	3.1415926535898
> for k,v in pairs(deserializedTable.v) do print(k,v) end
1	0
2	1
4	3
3	2
```




### Userdata Serialization

You may find yourself wanting to send _userdata_ (_C array_) variables, e.g. images for debugging purposes. This is not as simple as the normal Lua serialization. First, the data needs to be converted into a valid, null terminated _C string_. This is accomplished by converting the array data into a hex string. Second, you will want to retain the array metadata such as width/height and datatype. Finally, it may be the case that the array is larger than the maximum UDP packet size. This requires you to break up the array into multiple smaller packets and include enough information to reconstruct the array from, possibly out of order, messages.

We have defined a custom format for userdata serialization in order to meet these requirements. We refer to this data structure as an _array table_. The _array table_ is a special Lua table with the following fields:

```lua
name -- string name of the array
width -- width of the array
height -- height of the array
dtype -- string name of the C data type ('int8', 'int32', 'float64', etc)
data -- hex string of the data
```

We use the name field of the array to distinguish between different arrays and also to support breaking up larger arrays. The array _name_ has the following format:
```lua
'[array name].[array id (count)].[part number].[total number of parts]'
```


```lua
arrTables = serialize_array(ud, width, height, dtype, arrName, arrID)
```




## UDP Communication

