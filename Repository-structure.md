# Structure

* ns-3: Source code in C++ of the ns3 simulator with modifications to support 802.11ah. The source code is originally from ns3.23 but multiple modules from ns3.25 are backported to fix numerous TCP bugs.

   * scratch/ahsimulation: Contains the source code for running 802.11ah specific experiments using various udp and tcp implementations.

* forwardsocketdata: Source code in Typescript for the visualizer containing both nodejs webserver (to host and forward the socket data received from simulations) and the client source.

* SimulationBuilder: Source code in C# for combining multiple simulation parameters into a long list of simulations and running them. They can be ran locally or distributed over multiple servers with --host and --slave parameters.

* docs: Contains various documentation and illustration used in paper or reports.

* results: Contains the various csv analysis results compiled from all the simulations from a batch.

* setup: Contains the installation and bootscript for servers on the iMinds wall server. Adding the bootscript in the nodes in jFed will automatically install everything if things are missing and run the SimulationBuilder in slave mode.

* simulations: contains scripts to run simulations in batch

  * custom: contains custom simulations that are all run in parallel
      * startnodes.sh: starts 50 visualization webservers as endpoints for the various simulations started by runsimulations.sh
      * runsimulations.pl: Combines each .conf file with the common.conf file and starts the simulation. Each simulation will connect to a different visualizer webserver.
   
  * ipcamerabatch, firmwarebatch, sensorbatch: contains config and scripts to run the batch. The run.sh will compile all combinations and start the WCF host. It should be run on the host mentioned in the bootscript so each slave can connect and receive simulation jobs from the WCF service.

  * analyzebatch.pl will read out all nss files from the specified folder and extract the config parameters and the latest node statistics (avg, q1, median, q3, min, max). This resulting csv file can be opened in the analyzecsv.html page on the visualizer.

