## Standalone Install

BagelGui can be build via autoproj or [pybob](https://github.com/rock-simulation/pybob) build system.

```
mkdir bob-bagel-dev
cd bob-bagel-dev
git clone git@github.com:rock-simulation/pybob.git
cd pybob
bob-buildconf path=git@github.com:dfki-ric/bagel-buildconf.git
bob-bootstrap bagel_gui
```

Start the gui in a new terminal:

```
cd bob-bagel-dev
source env.sh
bagel_gui
```

### Dependencies on Ubuntu

The apt-get dependencies on Ubuntu are (they should be installed automatically via pybob or autoproj):

```
sudo apt-get install cmake libopenscenegraph-dev libqt4-dev zlib1g-dev\
libcvaux-dev libhighgui-dev libopencv-dev libqt4-opengl libqt4-opengl-dev
```


## Configuration

  The bagel gui is more or less a generic graph gui and needs the following
  configuration file:

  - **libs.txt**: Used by the generic [gui_app][] to load the bagel_gui
                  possible configuration:

```
cfg_manager_gui
bagel_gui
```

  -  **node_config.yml**: Used to load the possible node definitions for the
                          graph. possible configuration:

```
nodes:
  - name: input
    type: INPUT
    outputs: [name: out1]
  - name: pipe
    type: PIPE
    inputs: [name: in1, name: in2]
    outputs: [name: out1, name: out2]
  - name: output
    type: OUTPUT
    inputs: [name: in1]
```


## Execute

  To execute the gui start the [gui_app][] within the configuration folder
  where the tow configuration files are located.

  The bagel gui installs a configuration for editing bagel graph into:

  install/configuration/bagel_gui


## Overview

<img src="images/bagel_gui_full.png" />

The image shows a screenshot of the gui. On the left hand side is a graphical
representation of the loaded graph. The nodes and edges can be moved via drag
and drop. A new edge can be created by draging it from an output port to an
input port. Moving the mouse up and down while holding the middle mouse button
will zoom in and out of the graph at the current cursor position. Moving the
mouse with the right button moves the graph in the view. On the right hand side
there are options to load and save a graph file. One can add a new node to the
graph by selecting the type in the dropdown menu and push the ``add node``
button. The new node will be added at (0,0) coordinates in the view window.
The part in the green box is a generic gui for the [ConfigMaps][]. The nodes
and edges of the graph are stored in these [ConfigMaps][] and the gui allows
full access to the data. Also new data can be created by defining the data key
in the blue box and generating the data field with the button "add key", which
is also marked blue in the picture. To add the node information for a subgraph
you can choose the subgraph file and click on the `add subgraph` button (see
yellow marked area in the image).

The following features need to be implemented to replace the yEd solution:

* handle extern nodes
* fold / unfold nodes

## Graph

In the node properties (Open DataView with the 'D'-Button) each node can be configured.
For each input of the node the **merge function** is specified by the parameter 'type' as 'SUM' or 'PRODUCT'. The type influences also the bias parameter: 'SUM' -> bias is added, 'PRODUCT' -> bias is multiplied to the input.
The text in the **Description graph** can be changed by adding the key 'text' and varying it's value.

**Custom Subgraphs** can be loaded in a superior graph via File->AddSubgraphType.
Inputs and Outputs are sorted increasingly by the parameter 'order'.  When creating a new subgraph, you may want to start with creating all in- and outputs in the desired order, so you don't have to sort them afterwards manually via the 'order'-parameter.

**==0 and >0 nodes** return the value at input2, if the condition is true for input1 and return input3 if the condition is false.

**Connections** can be drawn either in DirectLineMode or rectangular. The setting can be changed by clicking Edit->DirectLineMode.
The **weights** of the connection can be edited in it's properties

[ConfigMaps]: http://rock-simulation.github.io/mars/de/d5d/configmaps.html
[gui_app]: https://github.com/rock-simulation/mars/tree/master/common/gui/gui_app
