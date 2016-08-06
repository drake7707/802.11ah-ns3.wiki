# Overall structure

## Overview
![](http://i.imgur.com/5FGOIyr.png)

## NS3-Simulation
The ns3 simulation is written in C++ (with some parts in C++11).

The project contains:

* Main: the main file is responsible for the entry point, configuring and running the simulation
 * configureChannel: configures the yans wifi channel
 * configureSTANodes: configures the stations 
 * configureAPNodes: configures the access point and hooks up trace sources
 * configureIPStack: configures the IP stack for both stations and AP
 * configureNodes: hooks up trace sources for all stations
 * sendStatistics: takes a snapshot of the node statistics and sends it to the visualizer

* Configuration: contains the configuration for the simulation and parses the values from the command line

* NodeEntry: contains all the hooked up events of the trace sources for a particular station

* Statistics: manages the statistics of the simulation

* NodeStatistics: contains the statistics of a particular node, which are updated in the NodeEntry.

* SimulationEventManager: manages the different simulation events, serializes them and sends them to the visualizer

* Helper: contains methods to pre-populate the ARP cache and route table of all nodes

## NodeJS

The nodeJS project acts as a webserver host for the visualizer data. An ns3 simulation can connect to a nodejs server which will forward the data to the webbrowser clients with a websocket (socket.io) in case of live data. It will also write the simulation data to a file which can be retrieved by the clients to compare simulations against each other.

The project contains:

* Program: the main program that configures the webserver and listens for incoming simulation data
 * setupSimulationListener: configures the socket to listen for incoming connections from a simulation.
 * setupExpress: configures the website host so webbrowsers can connect and retrieve the page
 * setupWebsocket: configures socket.io to accept bidirectional traffic on upgraded http connections
 * sendSimulationsToSocket: when the webbrowser client subscribes to multiple streams (= simulations) it will send each one in series either by reading out the stored nss file or forwarding the live data (when stream = live)

* SocketManager: Keeps track of all active websockets

## Website

The website visualizes the simulation data with an overview of the nodes and displays charts for each value tracked either for all nodes or for 1 specific node.

![](http://i.imgur.com/bbrpIRO.png)

The project contains:

* index.ts: the main file that establishes the websocket connection and has the update loop
* SimulationGUI: manages the GUI: draws the nodes, updates the properties of the selected node (or averages when nothing is selected), updates the TIM slot usage
* Charting: provides methods for the GUI to update the charts
* EventManager: parses the data received as events and updates the simulation statistics. It features an event queue where all events are stored and are processed in the main update loop. If too many events are in the queue it will force process the events.

The base path / will subscribe to the live simulation data.

To compare multiple simulations, specify them in the compare querystring with comma seperated names of the simulations ( /?compare=sim1,sim2,sim3 )