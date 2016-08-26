This guide will explain the rudimentary steps how to track extra values and add them to the visualizer

## Editing the ns3 simulation

1. Decide which value to track

2. Look up the ns3 documentation to see if there is any trace source available, if not edit the ns3 module to add a trace source yourself. This can be done by
 * Add a TraceValueCallback<T1,T2, ...> variable to the header of the class 

    `TracedCallback<uint32_t> m_collisionTrace;`
 * Add a typedef to the header of the class, describing the callback signature 

    `typedef void (* CollisionCallback)(uint32_t nrOfSlotsToBackOff);`

 * In the class implementation GetTypeId add the trace source definition:

    `    .AddTraceSource("Collision", "Fired when a collision occurred", 
      MakeTraceSourceAccessor(&RegularWifiMac::m_collisionTrace),
      "ns3::RegularWifiMac::CollisionCallback")
    `

 * Invoke the defined variable when the event occurs
    
     `m_collisionTrace(nrOfBackOffSlots);`

3. Hook up the trace source in configureNodes (or if it's application (TCP/UDP) related in the configureXXXServer and configureXXXClient methods)
    `Config::Connect("/NodeList/" + std::to_string(i) + "/DeviceList/0/$ns3::WifiNetDevice/Mac/$ns3::RegularWifiMac/$ns3::StaWifiMac/Collision", MakeCallback(&NodeEntry::OnCollision, n));`

4. Create a method in NodeEntry (header & implementation) to handle the callback

    ~~~~
    void NodeEntry::OnCollision(std::string context, uint32_t nrOfBackoffSlots) {
	cout << "Collision sensed" << endl;

	stats->get(this->id).NumberOfCollisions++;
    }
    ~~~~

5. Add the variable to NodeStatistics

    `    long NumberOfCollisions = 0;`

6. Add the variable at the end of the list to send over to the visualizer in the SimulationEventManager `onUpdateStatistics` method:

    ~~~~
    void SimulationEventManager::onUpdateStatistics(Statistics& stats) {
	for(int i = 0; i < stats.getNumberOfNodes(); i++) {
		send({"nodestats", std::to_string(i),
			...
			std::to_string(stats.get(i).NumberOfCollisions)
		});
    ~~~~

7. Add the extra value name in the list in the `onStatisticsHeader` method, this is necessary for the analyzer perl script later on.

8. That's it for the ns3 simulation. Compile with ./waf or run the script (which will automatically compile first)


## Editing the visualizer

The code is written in Typescript with Visual Studio Code

1. (Optional) Download [Visual Studio Code](https://code.visualstudio.com/)

2. Install typescript compiler (tsc) with the node package manager: `npm install -g typescript`

3. Run the typescript compiler (tsc) in the forwardsocketdata/public/js/custom/index folder. It will use the tsconfig.json and automatically watch all .ts files for changes and automatically recompile them and group them into main.js

4. In simulation.ts, in the NodeValue class add the extra variable for the value

    `    numberOfCollisions: number = 0;`

5. In eventmanager.ts in the processEvents(), parse the extra value and add it as parameter for the onStatsUpdated

    ~~~~
    case 'nodestats':
                    this.onStatsUpdated(ev.stream, ev.time, parseInt(ev.parts[2]),
                     ....
                     parseInt(ev.parts[37]));
    ~~~~

6. Change the signature of onStatsUpdated in eventmanager.ts to incorporate the new value and assign that parameter to the property in nodeValue

    ~~~~~
    onStatsUpdated(stream: string, timestamp: number, id: number, ... ,  numberOfCollisions: number) {
        ...
        nodeVal.numberOfCollisions = numberOfCollisions;
        ...
    }
    ~~~~

7. Edit the index.html in forwardsocketdata/public and add a table row for the property

    ~~~~
    <tr class="chartProperty nodeProperty" data-property="numberOfCollisions" data-max="*" data-min="0" data-type="LOWER_IS_BETTER">
        <td>Number of collisions</td>
        <td>---</td>
    </tr>
    ~~~~

    The data-property attribute has to correspond with the name of the variable in the NodeValue class. The data-min and data-max are used to specify hard limits (or automatically determined with *) to color the nodes. The data-type attribute can be either 'LOWER_IS_BETTER' or 'HIGHER_IS_BETTER'. 

8. And that's it, if you refresh the page the new property should be available and updated when the simulation is run