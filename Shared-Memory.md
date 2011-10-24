## Shared Memory Interface

Luar is a multi-process architecture in that there are multiple processes running simultaneously and at different frequencies. Luar is composed of two main processes: a Motion process and a Cognitive process. The Motion process runs at about 100 updates a second (~100Hz) and the Cognitive process runs at about 30 updates a second (~30Hz). 

Of course, there is data that need to be shared between these parallel processes. To accomplish this, Luar uses _shared memory_.
In Luar all shared memory interfaces are handled by special Lua modules called _Communication Managers_. In general a communication manager will end with __*cm.lua__ (e.g. _vcm.lua_ is the Vision Communication Manager and handles all of the shared memory vision information). The Communication Manager is designed to standardize and abstract all shared memory interfacing and to make adding additional shared memory variables easily.

<dl>
<lh>Every Communication Manager has the following special variables.</lh>
<dt>shared</dt>
<dd>
    - A table indicating the shared memory variables to define including the type and size of the variable.<br>
    - Each member of the shared table indicates a new shared memory segment.<br>
    - The variables in each segment are indicated by the members of each segment table.<br>

</dd>
<dt>shsize</dt>
<dd>
    - A table indicating the size of the shared memory segment to create.
<dd>
    - You can indicated the total size of the segment by adding it as a key to this table with size of the segment as the value.<br>
</dd>
    - The key should be the same used in the shared table.<br>
    - If no entry exists in the shsize table then the default size (2^16 bytes) is used.<br>
</dd>
</dl>

The second half of the communication managers in the creation of the shared memory segments and accessors for the data.
This is handled by the ```util.init_shm_segment``` function. This functions will only create/destroy a segment or variable if it is needed.
If the segment already exists and is the correct size then the current segment is used. Similarly for variables, new instances are only created if they do not already exist or the existing one is the incorrect size.

The accessors and setter functions are automatically created from the shared table structure. The same basic format is followed for all the segments/variables.

Simply put, the following entry:

```lua
shared.[segment name].[variable name]
```

will result in the following function definitions to access and set the data respectively:

```lua
get_[segment name]_[variable name]()
set_[segment name]_[variable name](val)
```

<dl>
<lh>The following data types are supported:</lh>
<dt>number</dt>
<dd>
    - single numbers are indicated by setting the value to a vector of length 1.<br>
    - <b>NOTE:</b> the accessor will return the number not a vector of length 1.
</dd>
<dt>vector/array</dt>
<dd>
    - fixed length arrays by setting the value to a vector of length n > 1<br>
    - the length of the array is specified by the size of the vector<br>
    - vector.zeros(4) indicates to the program to create an array of length 4 in the shared memory
</dd>
<dt>string</dt>
<dd>
    - variable length strings indicated by setting the value to any string<br>
    - the actual value set in the shared table is ignored, just the fact that it is a string is noted.
</dd>
<dt>c array</dt>
<dd>
    - fixed size c arrays indicated by setting the value to a number indicating the size in bytes of the array <br>
    - The accessor/setter for a c array accept and return userdata
</dd>
</dl>


__NOTE:__ When using the setters you must give it a variable of the correct size. (unless it is for the string)



***


## Example:

The following is how to setup an example Communication Manager we will call Test Communication Manager (tcm) with the lua module tcm.lua.

tcm.lua:

```lua
module(..., package.seeall);

require('util');
require('vector');

-- shared properties
shared = {};
shsize = {};

shared.segment1 = {};
shared.segment1.number_a = vector.zeros(1); -- vector of size 1 indicates a number
shared.segment1.vector_b = vector.zeros(3); -- vector of size > 1 indicates an array
shared.segment1.string_c = ' '; -- any string indicates a string (the actual value here is ignored when creating the block)

shared.segment2 = {};
shared.segment2.number_a = vector.zeros(1); -- vector of size 1 indicates a number

-- indicate segment size for segment2
shsize.segment2 = 2^12; -- bytes

-- initialize shared memory segments/variables and create accessors/setters
util.init_shm_segment(getfenv(), _NAME, shared, shsize);
```

This Communication Manager will have two shared memory segments indicated by the _segment1_ and _segment2_ fields in the table shared.
The actual segment names for these will be _tcmSegment1_ and _tcmSegment2_ respectively and _tcmSegment2_ will have a total size of 2^12 bytes.
<dl>
<lh>The variables in each segment are:</lh>
<dt>tcmSegment1</dt>
<dd>
    number_a - which has a size of 1</br>
    vector_b - which has a size of 3</br>
    string_c - which is a variable length string
</dd>
<dt>tcmSegment2</dt>
<dd>
    number_a - which has a size of 1
</dd>
</dl>


<dl>
<lh>The variables in each segment are:</lh>
<dt>tcmSegment1</dt>
<dd>
    number_a - which has a size of 1</br>
    vector_b - which has a size of 3</br>
    string_c - which is a variable length string
</dd>
<dt>tcmSegment2</dt>
<dd>
    number_a - which has a size of 1
</dd>
</dl>

<dl>
<lh></lh>
<dt>tcmSegment1</dt>
<dd>
    get_segment1_number_a()<br>
    get_segment1_vector_b()<br>
    get_segment1_string_c()<br>
    set_segment1_number_a(val)<br>
    set_segment1_vector_b(val)<br>
    set_segment1_string_c(val)
</dd>
<dt>tcmSegment2</dt>
<dd>
    get_segment2_number_a()<br>
    set_segment2_number_a(val)
</dd>
</dl>



The initialization also automatically creates accessors and setters for the shared memory variables.


Testing the Test Comminication Manager:

We can test the new tcm.lua module interactively Lua. First, make the tcm.lua file as shown above and open two terminals with an instance of Lua. Each line is a step in time.


<table border="1">

<tr>
<th>Terminal 01</th>
<th>Terminal 02</th>
</tr>

<tr>

<td>
```lua
> dofile('init.lua');
> require('tcm')
> tcm.set_segment1_number_a(4)
> 
> 
> 
> print(tcm.get_segment1_number_a())
1
> 
> tcm.set_segment1_vector_b({1,2,3})
>
> 
> tcm.set_segment1_string_c('hello')
> 
> 
> 
> print(tcm.get_segment1_string_c())
bye
> 
> print(tcm.get_segment2_number_a())
2
> 
```
</td>

<td>
```lua
> dofile('init.lua')
> require('tcm')
> 
> print(tcm.get_segment1_number_a())
4
> tcm.set_segment1_number_a(1)
> print(tcm.get_segment1_number_a())
1
> 
>
> print(tcm.get_segment1_vector_b())
{1, 2, 3}
>
> print(tcm.get_segment1_string_c())
hello
> tcm.set_segment1_string_c('bye')
WARNING: Input size 3 != current block size 5. Resizing string_c block.
>
> tcm.set_segment2_number_a(2)
> 
> 
> 
```
</td>

</tr>

</table> 
