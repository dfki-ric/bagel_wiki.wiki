# Bagel Robot

This tutorial shows how to control a robot in MARS via a Bagel graph.

1. We start by running the wizzard "bagel_magic":

* If Bagel is installed from source:

```
  cd bob-magic-dev
  source env.sh
  cd bagel/bagel_magic
  python gui.py
```

* If Bagel is installed from binary release [link](https://github.com/dfki-ric/bagel_wiki/releases) start the software depending on your operating system:

** macOS: Start the `BagelMagic.app`
** Windows: Start the `run.bat` in the downloaded folder
** Ubuntu: Start `BagelMagic` in the downloaded folder

If the wizzard is running you should see the following GUI:

<br />
<img width="600px" src="images/bagel_magic_h.png" /> <br />


2. Make the environment and robot selection as shown in:

<br />
<img width="600px" src="tutorials/bagel_robot/images/BagelMagic_GUI.png" /> <br />

To test the selection you can start MARS with button `6` in the wizzard.
You should see a simple Kephera like robot in a squared environment:

<img width="600px" src="tutorials/bagel_robot/images/robo2.png" /> <br />
