# Bagel Robot

This tutorial shows how to control a robot in MARS via a Bagel graph.

## 1. We start by running the wizard "bagel_magic":

* If Bagel is installed from source:

```
  cd bob-magic-dev
  source env.sh
  cd bagel/bagel_magic
  python gui.py
```

* If Bagel is installed from binary release [link](https://github.com/dfki-ric/bagel_wiki/releases) start the software depending on your operating system:

  * macOS: Start the `BagelMagic.app`
  * Windows: Start the `run.bat` in the downloaded folder
  * Ubuntu: Start `BagelMagic` in the downloaded folder
    **Note**: You don't have to use the install option.

If the wizard is running you should see the following GUI:

<br />
<img width="600px" src="images/bagel_magic_h.png" /> <br />


## 2. Make the environment and robot selection as shown in:

<br />
<img width="600px" src="tutorials/bagel_robot/images/BagelMagic_GUI.png" /> <br />

To test the selection you can start MARS with button `6` in the wizard.
You should see a simple Kephera like robot in a squared environment:

<img width="600px" src="tutorials/bagel_robot/images/robo2.png" /> <br />

## 3. Prepare the simulation configuration

For the example setup a Python script is installed which controls the robot.
This script will produce a conflict if we want to control the robot with a
Bagel graph. Additionally, the distance sensors, depicted as red lines, are not
visible in the DataBroker modle which is used to connect inputs and outputs of
the Bagel graph with the simulation. So we first have to adapt the Python
script to 1. not write motor values for the robot and 2. provide the distance
sensors to DataBroker.

For the following instruction we consider "$BAGEL_ROOT" as local installation
folder. The local installation folder depends on how and where you have
installed BagelMagic:

1. macOS Binaraies: /Application/BagelMagic.app/Contents/MacOS/
2. Windows Binaries: The folder that you extracted form the zip archieve
3. Ubuntu Binaries: The folder that you extracted from the tgz archieve
4. Intallation from source: If you used the `bootstrap_magic.sh` script
   the root folder should be `bob-magic-dev` from where you started the script.
   *Note:* You cannot move the installed folder. If you want to change the
   installation folder you have to run the bootstrap script from the new
   folder.

The MARS configuration file for a selected robot is defined by the selected
BagelGraph to control the robot. In our example the graph name is `robo2` and
the version is  `1.0.0`. The configuration can then be found in
`$BAGEL_ROOT/install/configuration/mars/graph_name/graph_version` so in our
case:

   `$BAGEL_ROOT/install/configuration/mars/robo2/1.0.0/`

Within that folder the Python script that is executed is
`python/mars_plugin.py`. To prevent the script from writing robot commands
we comment the setMotor function calls as shown in:

<br />
<img width="600px" src="tutorials/bagel_robot/images/no_commands.png" /> <br />

To add the distance sensors to DataBroker we can add two lines as shown in:

<br />
<img width="600px" src="tutorials/bagel_robot/images/sensor_to_databroker.png" /> <br />

### 4. Create first bagel graph

If we open the BagelGUI with button `5` in the wizard the selected control
graph is automatically loaded into the GUI. By default we have to nodes, one
for each motor of the robot, where the outputs of the nodes are also outputs
of the graph (marked orange) that can be accessed via DataBroker.

<br />
<img width="600px" src="tutorials/bagel_robot/images/start_graph.png" /> <br />

Whether a port is transferred to DataBroker or not can be toggled by right
clicking on the port and selecting toggle interface:

<br />
<img width="300px" src="tutorials/bagel_robot/images/toggle_interface.png" /> <br />

Three modes are available:

1. White: the port is invisible for DataBroker
2. Orange: the port is exported to DataBroker
3. Yellow: the port is exported to DataBroker through the whole control
hierarchy. **Note:** This mode is not fully implemented yet.

To test the graph we can toggle to two intput ports and save the model `Database->Store Model` or the button `save model` on the lower right corner of the
GUI.

After changing a graph we have to compile it with the button in are `3` of the
wizard. *Note:* If you forget to compile the graph an old version is loaded
into MARS which is currently a typical pitfall.


