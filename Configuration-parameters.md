## General parameters

 * Name: the name of the simulation
 * Seed: the seed that is used for all random number generators

 * SimulationTime: the time the simulation should run in seconds, it does not include the CoolDownPeriod where no more extra data is generated, but clients can still process their queues.
 * CoolDownPeriod: the time after the simulation where new traffic isn't being generated anymore but frames in queues are still processed.
 * MaxTimeOfPacketsInQueue: The frames in EDCA queues expire after a while if this is not set high enough.

## Stations and TIM/RAW configuration
 * Nsta: the number of stations to spawn
 * NRawSta: the number of stations that's used to calculate the TIM group. If it's default -1 it will be the same as Nsta. It should be divisible by NGroup to prevent rounding errors. This is useful if you want to force stations into 1 group (for example 20 STA and 4 TIM groups with NRawSta = 20 will assign 5 stations to each group, setting the NRawSta to 80 makes all groups have 20 stations and the 20 stations will all be assigned to the first group). This is handy to make accurate assessments of collisions etc. without having to have each TIM group filled with stations, which slows down the simulation significantly.
 
 * NGroup: the number of TIM groups (and thus RAW periods) there are.
 * NRawSlotNum: the number of RAW slots each RAW period has (for the subslotting mechanism)
 * NRawSlotCount: Used to calculate the slot duration, -1 will automatically determine it based on the NRawSlotNum.
 * SlotFormat: 0/1, the slot format is dependent on how many bits are used in the RPS. -1 will automatically derive it from NRawSlotNum. Both NRawSlotCount and SlotFormat determine the duration according to duration = 500µs + 120 * NRawSlotCount. The slot format should be 1 if the NRawSlotCount is bigger than 8 bits or 256.

### Contention within RAW slot
If the contention within a RAW slot is more important than the number of stations then you can use the following parameters. The NSta and NRawSta will be calculated automatically. This is handy to reduce the number of stations and make the contention consistent for comparison when the number of RAW slots or TIM groups change.
 * ContentionPerRAWSlot: The number of contention there has to be between stations inside a RAW slot. 0 means a single station per RAW slot and is contented. Set to -1 (default) to not use contention based configuration and fall back to the NSta settings.
 * ContentionPerRAWSlotOnlyInFirstGroup: If true only the first TIM group will be filled with stations according to the required contention. This is useful to reduce the number of stations and speed up the simulation, presuming that all stations do the same thing and each TIM group is most likely equivalent to the others.

## AP Configuration

 * BeaconInterval: The interval of the AP beacons. To get a full DTIM cycle you need to multiply this value by NGroup.
 * APAlwaysSchedulesForNextSlot: this will force the AP to always schedule frames for the next time a RAW slot for the destination is active and will not attempt to reply immediately even if the station is listening if set to true.
 * APScheduleTransmissionForNextSlotIfLessThan: the AP will check if it can send its reply before the RAW slot expires to avoid the station having to wait an entire DTIM cycle. Due to progagation it transmission is not instant. To prevent transmitting frames at the end of the RAW slot the AP will schedule frames to the next RAW slot if there is less time remaining in the slot than this configuration value (in microseconds).

## Distance, coding scheme and propagation model

 * Rho: the radius from the AP that each station will randomly fall in. Depending on the selected MCS it will either be able to communicate or be too far away
 * PropagationLossExponent: Exponent gamma of the log propagation model, default values are outdoors
 * PropagationLossReferenceLoss: Reference loss of the log propagation model

 * DataMode: the datamode of a station (check MCStoWifiMode for more details which modes are available. For example 'MCS2_0' is MCS0 at 2Mhz bandwidth.

## Traffic

 * TrafficType: the kind of traffic that the stations have to generate. Options are udp, udpecho, tcpecho, tcpipcamera, tcpfirmware and tcpsensor. 
 * TrafficInterval: depends on the traffic type. For udp, udpecho and tcpecho it is the interval between transmitting new packets from the client to the server. For tcpipcamera it is not used, for tcpfirmware it's the version check interval and for tcpsensor it's the measurement interval.
 * TrafficIntervalDeviation: the deviation from the interval to prevent every station sending at the exact same periodicity each time. (for example a traffic interval of 10000ms and deviation of 1000ms will select random intervals between 9500ms and 10500ms). Only applicable for udp, udpecho and tcpecho.
 
## TCP Settings

 * MinRTO: the minimum retransmission timeout for TCP sockets (in microseconds). 
 * TCPConnectionTimeout: the timeout for the connection establishing attempt.
 * TCPSegmentSize: the size of a TCP segment in bytes.
 * TCPInitialSlowStartThreshold: the initial slow start threshold in number of segments.
 * TCPInitialCwnd: the initial TCP congestion window in number of segments.

## Traffic type specific

### IP Camera

 * IpCameraMotionPercentage: the probability the ip camera detects motion each traffic interval.
 * IpCameraMotionDuration: the time in seconds to stream data if motion was detected.
 * IpCameraDataRate: the datarate of the stream in kbps.

### Firmware 

 * FirmwareSize: the size of the firmware to transfer to the clients in bytes.
 * FirmwareBlockSize: the size of a block of the firmware in bytes. When the server is transferring the firmware it will send it in blocks of this size. The client has to acknowledge each block in the application layer and notify the server it has received it successfully or it was corrupted.

 * FirmwareCorruptionProbability: the probability that a received firmware block is corrupt at the client and the client has to request the block again.
 * FirmwareNewUpdateProbability: the probability that the version of the client is outdated and it needs to request the new update. The client will transmit its version on each traffic interval.

## Sensor

 * SensorMeasurementSize: The size of the measurement to send to the server on each traffic interval.

## Visualizer

* VisualizerIP: the ip or hostname of the visualization server, leave empty or set to 'none' to not send data
* VisualizerPort: the port of the visualization server
* VisualiserSamplingInterval: the sampling interval for sending data to the visualizer

## Writing to files

* APPcapFile: The name format of the .pcap file that is generated from the network data of the AP 
* NSSFile: The full path of the .nss simulation file to write. All data sent to the visualizer will be written to the file. Note: if a visualizer is active it will also save the nss file in its simulations folder.

