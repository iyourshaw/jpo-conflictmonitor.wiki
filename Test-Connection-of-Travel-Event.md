# Test for Connection of Travel Events

# 1. Connected Path

## Inputs
At the same intersection:
* MAPs - every 1000 ms
* SPATs - every 100 ms
* BSMs - every 100 ms travelling straight through intersection on a connected path

## Test Script
[Script: ConnectionOfTravel-connected.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/ConnectionOfTravel-connected.csv)

[BSM Data: Connected](BSMData/BSM_Connected.jsonl)

[[/images/IntegrationTestScripts/ConnectionOfTravel-connected.png|Connected path through intersection]]

## Output Topic
topic.CmConnectionOfTravelEvent

## Expected Output
One Connection of Travel Event on the topic.

In Conflict Visualizer Data Selector Query, one ConnectionOfTravelEvent under intersection ID 12109.

## Actual Output
```
Topic: topic.CmConnectionOfTravelEvent
Key: {"rsuId":"10.11.81.12","intersectionId":12109,"region":0}
Offset: 0
Timestamp: 1711342287129
Value: 
{
    "eventGeneratedAt":1711342287196,
    "eventType":"ConnectionOfTravel",
    "intersectionID":12109,
    "roadRegulatorID":-1,
    "timestamp":1711342267214,
    "ingressLaneID":2,
    "egressLaneID":14,
    "source":"{ rsuId='10.11.81.12', intersectionId='12109', region='0'}",
    "connectionID":1
}
```

Visualizer:
[[/images/IntegrationTestScripts/ConnectionOfTravel-connected-visualizer.png|Connection of Travel Visualizer Query]]

## Comments
- Connection ID does not match signal group ID (should be 2)
- Region in 'source' should be -1


# 2. Unconnected Path

## Inputs
* MAPs every 1000 ms
* SPATs every 100 ms
* BSMs, 100 ms, entering the intersection on a ingress lane then making a u-turn and exiting onto an unconnected egress lane. 

## Test Script
[Script: ConnectionOfTravel-u-turn.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/ConnectionOfTravel-u-turn.csv)

[BSM Data: U-Turn](BSMData/BSM_UTurn.jsonl)

[[/images/IntegrationTestScripts/ConnectionOfTravel-UTurn.png|U-turn path]]

## Expected Output
One Connection of Travel Event

## Actual Output

This test worked intermittently.  The first time run it produced no event (but did produce a BSM event).  The second run produced 2 Connection of Travel Events with the same kafka timesamp as the second BSM event:

```
Topic: topic.CmConnectionOfTravelEvent
Key: 12109_3_5
Offset: 0
Timestamp: 1675230269112
Value: {
    "eventGeneratedAt":1675230269234,
    "eventType":"ConnectionOfTravel",
    "timestamp":0,
    "roadRegulatorId":-1,
    "intersectionId":12109,
    "ingressLaneId":3,
    "egressLaneId":5,
    "connectionId":-1
}
% Reached end of topic topic.CmConnectionOfTravelEvent [0] at offset 1

Topic: topic.CmConnectionOfTravelEvent
Key: 12109_3_5
Offset: 1
Timestamp: 1675230269112
Value: {
    "eventGeneratedAt":1675230312485,
    "eventType":"ConnectionOfTravel",
    "timestamp":0,
    "roadRegulatorId":-1,
    "intersectionId":12109,
    "ingressLaneId":3,
    "egressLaneId":5,
    "connectionId":-1
}
% Reached end of topic topic.CmConnectionOfTravelEvent [0] at offset 2
```
Third and fourth runs produced BSM Events, but no connection of travel events.

## Comment
- Intermittent result
- This script causes the following exception which shuts downt the intersectionEvent topology:
```
org.apache.kafka.streams.errors.StreamsException: Exception caught in process. taskId=0_0, processor=KSTREAM-SOURCE-0000000000, topic=topic.CMBsmEvents, partition=0, offset=0, stacktrace=java.lang.NullPointerException
        at us.dot.its.jpo.conflictmonitor.monitor.analytics.SignalStateVehicleCrossesAnalytics.getSignalStateEvent(SignalStateVehicleCrossesAnalytics.java:74)
        at us.dot.its.jpo.conflictmonitor.monitor.topologies.IntersectionEventTopology.lambda$build$3(IntersectionEventTopology.java:291)
        at org.apache.kafka.streams.kstream.internals.KStreamFlatMap$KStreamFlatMapProcessor.process(KStreamFlatMap.java:45)
        at org.apache.kafka.streams.processor.internals.ProcessorNode.process(ProcessorNode.java:146)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forwardInternal(ProcessorContextImpl.java:253)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:232)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:191)
        at org.apache.kafka.streams.kstream.internals.KStreamFlatMap$KStreamFlatMapProcessor.process(KStreamFlatMap.java:48)
        at org.apache.kafka.streams.processor.internals.ProcessorNode.process(ProcessorNode.java:146)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forwardInternal(ProcessorContextImpl.java:253)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:232)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:191)
        at org.apache.kafka.streams.processor.internals.SourceNode.process(SourceNode.java:84)
        at org.apache.kafka.streams.processor.internals.StreamTask.lambda$process$1(StreamTask.java:731)
        at org.apache.kafka.streams.processor.internals.metrics.StreamsMetricsImpl.maybeMeasureLatency(StreamsMetricsImpl.java:809)
        at org.apache.kafka.streams.processor.internals.StreamTask.process(StreamTask.java:731)
        at org.apache.kafka.streams.processor.internals.TaskManager.process(TaskManager.java:1296)
        at org.apache.kafka.streams.processor.internals.StreamThread.runOnce(StreamThread.java:784)
        at org.apache.kafka.streams.processor.internals.StreamThread.runLoop(StreamThread.java:604)
        at org.apache.kafka.streams.processor.internals.StreamThread.run(StreamThread.java:576)

        at org.apache.kafka.streams.processor.internals.StreamTask.process(StreamTask.java:758)
        at org.apache.kafka.streams.processor.internals.TaskManager.process(TaskManager.java:1296)
        at org.apache.kafka.streams.processor.internals.StreamThread.runOnce(StreamThread.java:784)
        at org.apache.kafka.streams.processor.internals.StreamThread.runLoop(StreamThread.java:604)
        at org.apache.kafka.streams.processor.internals.StreamThread.run(StreamThread.java:576)
Caused by: java.lang.NullPointerException: null
        at us.dot.its.jpo.conflictmonitor.monitor.analytics.SignalStateVehicleCrossesAnalytics.getSignalStateEvent(SignalStateVehicleCrossesAnalytics.java:74)
        at us.dot.its.jpo.conflictmonitor.monitor.topologies.IntersectionEventTopology.lambda$build$3(IntersectionEventTopology.java:291)
        at org.apache.kafka.streams.kstream.internals.KStreamFlatMap$KStreamFlatMapProcessor.process(KStreamFlatMap.java:45)
        at org.apache.kafka.streams.processor.internals.ProcessorNode.process(ProcessorNode.java:146)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forwardInternal(ProcessorContextImpl.java:253)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:232)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:191)
        at org.apache.kafka.streams.kstream.internals.KStreamFlatMap$KStreamFlatMapProcessor.process(KStreamFlatMap.java:48)
        at org.apache.kafka.streams.processor.internals.ProcessorNode.process(ProcessorNode.java:146)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forwardInternal(ProcessorContextImpl.java:253)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:232)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:191)
        at org.apache.kafka.streams.processor.internals.SourceNode.process(SourceNode.java:84)
        at org.apache.kafka.streams.processor.internals.StreamTask.lambda$process$1(StreamTask.java:731)
        at org.apache.kafka.streams.processor.internals.metrics.StreamsMetricsImpl.maybeMeasureLatency(StreamsMetricsImpl.java:809)
        at org.apache.kafka.streams.processor.internals.StreamTask.process(StreamTask.java:731)
        ... 4 common frames omitted
```







