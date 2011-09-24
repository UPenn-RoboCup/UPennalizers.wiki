This page contains instructions on how to install the program. These instructions will go over how to setup a personal computer for development or simulation and on all supported robot platforms.

### Personal Computer

First install the third party packages:

    sudo apt-get install build-essential liblua5.1-0-dev swig

Then check out the git repository:

    git clone https://github.com/UPenn-RoboCup/UPennalizers.git

Compiling the code will depended on which platform you plan to run it on. The following sections have any instructions on how to setup each platform.

### Webots Simulator

Download and install the [Webots Simulator](http://www.cyberbotics.com/download).<br>

  **NOTE:** If you choose to install Webots from the tar ball then you should install the Webots directory to /usr/local/ (alternatively you can just create a link, webots, in your /usr/local/ directory to wherever you decided to install Webots).

Set the team to the WebotsController:

    cd /usr/local/webots/projects/contests/robostadium/controllers
    sudo mv nao_team_1 nao_team_1.bak
    sudo ln -s ~/UPennalizers/WebotsController nao_team_1

### Nao Robot

