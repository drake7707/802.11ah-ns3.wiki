
## ns3 simulation

1. Clone the project from git

2. Follow the instructions on https://www.nsnam.org/wiki/Installation to prepare all dependencies 

3. Configure waf: 
> CXXFLAGS="-std=c++0x" ./waf configure --disable-examples --disable-tests

4. Edit the visahsim.sh or other scripts to suit your needs. Make sure the visualizer IP is set to localhost

5. Run the script to start the simulation (if you use the visualizer start it first)

## Visualizer

1. Install nodejs

2. Run the visualizer with (in the forwardsocketdata folder)
> nodejs index.js 

3. Browse to http://localhost:8080 in your favorite webbrowser (Chrome seems to work best with large datasets)
