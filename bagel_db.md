# Using the Bagel Database

Advancing the concept of having a robot-specific branch of bagel/bagel_control, now all bagel nodes are managed by a bagel database, namely bagel/bagel_db.
Here, you find xrock (or magic) models which can be transformed into bagel graphs. In addition, multiple versions of models are stored, so that different applications can rely on different model versions to avoid destroying a working graph just by updating any subgraph. There are different tools available to import or export models or to get diverse model and version information.

## Drock (or Magic) Model Tools

- install bagel/xrock_bagel_tools

- then "bagel" will show you all possible tools and arguments

## Version Management

- each model has its own version

- versioning should be done with Release.Major.Minor (e.g. 1.2.1)

  - Release: indicates a stable branch, that is well tested

  - Major: changed happened, that required interface changes

  - Minor: small bugfixes and small improvements that did not require interface changes

- currently, within one graph and its subgraphs, extern nodes of only one version at a time is supported

  - graph-based models of different versions can be used simultaneously

  - other version names are possible but should be used only for experimental stages

## bagel_db

- bagel/bagel_db contains all available models and extern nodes with all available versions

  - info.yml lists all of them

  - the GitLab group ''bagel_extern_nodes'' holds all repos for the external nodes

- models can be manipulated with the drock_gui

  - install package bagel/drock_gui_model

- for extern nodes, a repository and a hash id is provided to maintain a certain version

  - for development purposes, a hash id can be set to master to always test the latest version

  - extern nodes are checked out into \<rock_dev\>/tmp/bagel/extern_nodes/\<model_name\>/\<version\>/...

      - if you change code here and install, you'll see the changes you made
  - to generate a new version of an extern node:
     1. load extern node model in the gui and save with the new version.
     2. edit the hash id in the model.yml of the new version

  - to add a new extern node use add_to_bagel_db:
       add_to_bagel_db $PATH_TO_THE_NODE_DIR $PATH_TO_BAGEL_DB $VERSION $GIT_REPO $HASH

- to add existing bagel nodes to the bagel_db (including converting into model) one can call the model_to_bagel command (with appropriate arguments)

  - it is beneficial to use for now a unique graph-specific model version

  - afterwards one can modify the graphs with the drock gui and store it using an appropriate model name following the version scheme

      - tip: use the bagel_model_info command (with appropriate arguments) to list the currently used versions of all graph nodes

  - to transfer existing init parameters to the model, one can use the init_parameters_to_graph command (with appropriate arguments)

- to install a model, use the model_to_bagel command (with appropriate arguments) 

  - the installed graph files can be found in \<rock_dev\>/install/share/bagel/models/\<model_name\>/\<version\>/...

  -  the installed extern nodes can be found in \<rock_dev\>/install/lib/bagel/\<model_name\>/\<version\>/lib/bagel/...

 
