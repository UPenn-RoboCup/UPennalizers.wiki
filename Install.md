This page contains instructions on how to install the program. These instructions will go over how to setup a personal computer for development or simulation.

### Personal Computer

First install the third party packages:

    sudo apt-get install build-essential lua5.1 liblua5.1-0-dev swig libboost1.40-dev

Then check out the git repository:

    git clone https://github.com/UPenn-RoboCup/UPennalizers.git

Compiling the code will depended on which platform you plan to run it on. The following sections have any instructions on how to setup each platform.

### Webots Simulator

Download and install the [Webots Simulator](http://www.cyberbotics.com/download).<br>

Set the team to the WebotsController:

    cd /usr/local/webots/projects/contests/robostadium/controllers
    sudo mv nao_team_1 nao_team_1.bak
    sudo ln -s ~/UPennalizers/WebotsController nao_team_1


**NOTE:** If you choose to install Webots from the tar ball then you should install the Webots directory to /usr/local/ (alternatively you can just create a link, webots, in your /usr/local/ directory to wherever you decided to install Webots).


### Setting up Webots

Once everything else has been set up, you're finally ready to set up Webots to run the code base! First, navigate into your svn directory, and then into the WebotsController directory. Inside this directory, run the following:

     ln -s nao_lua.sh nao_webots

Next, run the following:

     cd /usr/local/webots/projects/contests/robotstadium/controllers
     sudo ln -s <the full path to your current robocup directory>/WebotsController nao_webots

Now, open webots and do the following.

  1)Press stop

  2)Press open

  3)Open 'Nao1.wbt'

  4)On the left side bar, expand the 'Player1' menu

  5)Click on the Controller option

  6)Click the '...' button that appears on the bottom of the bar

  7)Select nao_webots

  8)Select OK

  9)Press play

### Nao Robot

If you are going to be using the code on the Nao robots you will need to [download the NaoQi SDK and Cross-Compilation Toolchain](http://users.aldebaran-robotics.com/) provided by Aldebaran. Version 1.10 is the last tested and verified working NaoQi release we use.

In order to compile the our NaoQi module you need to set the environment variables `NaoqiSDK` and `NaoqiCTC` to the path to the extracted NaoQi SDK and CTC respectively.