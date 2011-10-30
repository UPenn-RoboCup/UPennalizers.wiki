### Webots Simulator

Download and install the [Webots Simulator](http://www.cyberbotics.com/download).<br>

__NOTE:__ If you choose to install Webots from the tar ball then you should install the Webots directory to `/usr/local/`. If you are using a Mac it is fine to leave it in `/Applications/Webots`.

For the rest of the instructions _$WEBOTS_HOME_ is the top level directory where webots is installed. (`/usr/local/webots` for Linux or `/Applications/Webots` for MacOSX).

Set the team to the WebotsController:

    cd $WEBOTS_HOME/projects/contests/robostadium/controllers
    sudo mv nao_team_0 nao_team_1.bak
    sudo ln -s ~/UPennalizers/WebotsController nao_team_0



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