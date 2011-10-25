Now that you have your development computer and robot (or simulation environment) setup we can compile and run the code. This page will go over how to compile and update the code to use with each robot or simulation.

## Compiling the Code

The `UPennalizers/Lib` directory contains all of the library code that you will need to compile. This directory contains all of the platform specific libraries as well as the platform independent libraries. We provide a _Makefile_ that will make compiling the code for your desired platform easy.

From the `UPennalizers/Lib` directory you will need to run:
```
make <platform>
```

where `<platform>` is the platform from the list below that you are using.

<table border="1" align="center">
<tr>
<th>platform</th><th>description</th>
<tr>
<td>setup_webots</td><td>Compiles and sets up the code for the Nao Webots simulation</td>
</tr><tr>
<td>setup_webots_op</td><td>Compiles and sets up the code for the DARwIn OP Webots simulation</td>
</tr><tr>
<td>setup_nao</td><td>Compiles and sets up the code to run on the Nao robot</td>
</tr><tr>
<td>setup_op</td><td>Compiles and sets up the code to run on the DARwIn OP robot</td>
</tr>
</table> 

For example, to compile the code to use with the Nao Webots simulator you would run:
```
make setup_webots
```

The _Makefile_ will compile all the necessary code for your platform and copy the resulting libraries into the `UPennalizers/Player/Lib` directory so that they will be available to the main Lua program.


## Updating Robot Code

When developing for the actual robots you will need to copy any changes you make onto the robot. This is simply done by replacing the `~/Player` directory on the robot with your `UPennalizers/Player` folder.

We recommend setting up a script using _rsync_ to make pushing changes to your robot easier. This is the command we use:
```
rsync -avr --exclude=".*" UPennalizers/Player/* robot@192.168.0.101:Player/
```

## NaoQi

If you are using the Nao robot then you will also have to compile our custom NaoQi module.
