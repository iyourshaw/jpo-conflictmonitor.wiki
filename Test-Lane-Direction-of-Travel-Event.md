# Test for Lane Direction of Travel Event

## Inputs
At the same intersection:
* MAPs - every 1000 ms
* SPATs - every 100 ms
  * ProtectedClearance [2,6]
  * StopAndRemain [4]
* BSMs - every 100 ms travelling straight through intersection on a connected path

## Output Topic
topic.CmLaneDirectionOfTravelEvent

## Test Script
[Script: ConnectionOfTravel-connected.csv](IntegrationTestScripts/ConnectionOfTravel-connected.csv)

[BSM Data:](BSMData/BSM_Connected.jsonl)

[[images/IntegrationTestScripts/ConnectionOfTravel-connected.png|BSM Path]]

## Expected Output
2 Direction of Travel Events: one each for ingress and egress lanes 2 & 14

## Actual Output
Produces the following intermittently (sometimes the topology crashes and there is no event produced)
```
Topic: topic.CmLaneDirectionOfTravelEvent
Key: 12109
Offset: 1
Timestamp: 1675375699604
Value: 
{
    "eventGeneratedAt":1675375699628,
    "eventType":"LaneDirectionOfTravel",
    "timestamp":1675375677065,
    "roadRegulatorID":0,
    "intersectionID":12109,
    "laneID":2,
    "laneSegmentNumber":1,
    "laneSegmentInitialLatitude":39.58789547917025,
    "laneSegmentInitialLongitude":-105.09074664203877,
    "laneSegmentFinalLatitude":39.58755925365208,
    "laneSegmentFinalLongitude":-105.09065270216114,
    "expectedHeading":347.80151276965853,
    "medianVehicleHeading":347.05,
    "medianDistanceFromCenterline":11.798094258289522,
    "aggregateBSMCount":14
}
```

## Comments
- No event is produced for the egress lane, 
- This topology sometimes crashes with a "concurrent modification" exception after which no events are produced.
- The event could be made to be geojson for easy display by consumers
