### Webots Simulator

Download and install the [Webots Simulator](http://www.cyberbotics.com/download).

For the rest of the instructions _$WEBOTS_HOME_ is the top level directory where webots is installed. If you choose to install Webots from the tar ball then _$WEBOTS_HOME_ should be `/usr/local/`. If you are using a Mac it is fine to leave it in `/Applications/Webots`.

Set Nao team to the WebotsController:

```shell
cd $WEBOTS_HOME/projects/contests/robotstadium/controllers
sudo mv nao_team_1 nao_team_1.bak
sudo ln -s ~/UPennalizers/WebotsController nao_team_1
```

Set DARwIn team to the WebotsController

```shell
cd $WEBOTS_HOME/projects/contests/robotstadium/controllers
sudo mv darwin-op_team_1 darwin-op_team_1.bak
sudo ln -s ~/UPennalizers/WebotsController darwin-op_team_1
```

Now When _robotstadium_ is started in Webots, choose either _robotstadium_darwin-op_vs_darwin-op.wbt_ or _robostadium_nao_vs_nao.wbt_, then it will automatically start our code for Team 1.

You will see two error dialogs from Webots saying that it can not find _nao_team_1.c_. This is expected, just press _OK_.

__NOTICE__ If you want to play _robostadium_darwin-op_vs_nao.wbt_ or _robostadium_nao_vs_darwin-op.wbt_, two different copy of UPennalizers are required with controller path set to each WebotsController. 

<!--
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
-->