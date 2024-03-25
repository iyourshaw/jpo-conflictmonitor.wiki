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
[Script: ConnectionOfTravel-connected.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/ConnectionOfTravel-connected.csv)

[BSM Data: BSM_Connected.jsonl](BSMData/BSM_Connected.jsonl)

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
- No event is produced for the egress lane.
- Specify units in name of "medianDistanceFromCenterline" property.
- The event could be made to be geojson for easy display by consumers.
- Consider aggregating these segment events from the same lane to avoid producing multiple events.
- This topology sometimes crashes with a "concurrent modification" exception after which no events are produced.  Example:
```
  org.apache.kafka.streams.errors.StreamsException: Exception caught in process. taskId=0_0, processor=KSTREAM-SOURCE-0000000000, topic=topic.CmLaneDirectionOfTravelEvent, partition=0, offset=7, stacktrace=java.util.ConcurrentModificationException
        at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1043)
        at java.base/java.util.ArrayList$Itr.next(ArrayList.java:997)
        at us.dot.its.jpo.conflictmonitor.monitor.models.assessments.LaneDirectionOfTravelAggregator.add(LaneDirectionOfTravelAggregator.java:32)
        at us.dot.its.jpo.conflictmonitor.monitor.topologies.assessments.LaneDirectionOfTravelAssessmentTopology.lambda$buildTopology$1(LaneDirectionOfTravelAssessmentTopology.java:130)       
        at org.apache.kafka.streams.kstream.internals.KStreamAggregate$KStreamAggregateProcessor.process(KStreamAggregate.java:119)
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
Caused by: java.util.ConcurrentModificationException: null
        at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1043)
        at java.base/java.util.ArrayList$Itr.next(ArrayList.java:997)
        at us.dot.its.jpo.conflictmonitor.monitor.models.assessments.LaneDirectionOfTravelAggregator.add(LaneDirectionOfTravelAggregator.java:32)
        at us.dot.its.jpo.conflictmonitor.monitor.topologies.assessments.LaneDirectionOfTravelAssessmentTopology.lambda$buildTopology$1(LaneDirectionOfTravelAssessmentTopology.java:130)       
        at org.apache.kafka.streams.kstream.internals.KStreamAggregate$KStreamAggregateProcessor.process(KStreamAggregate.java:119)
        at org.apache.kafka.streams.processor.internals.ProcessorNode.process(ProcessorNode.java:146)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forwardInternal(ProcessorContextImpl.java:253)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:232)
        at org.apache.kafka.streams.processor.internals.ProcessorContextImpl.forward(ProcessorContextImpl.java:191)
        at org.apache.kafka.streams.processor.internals.SourceNode.process(SourceNode.java:84)
        at org.apache.kafka.streams.processor.internals.StreamTask.lambda$process$1(StreamTask.java:731)
        at org.apache.kafka.streams.processor.internals.metrics.StreamsMetricsImpl.maybeMeasureLatency(StreamsMetricsImpl.java:809)
        at org.apache.kafka.streams.processor.internals.StreamTask.process(StreamTask.java:731)
        ... 4 common frames omitted
        at org.apache.kafka.streams.processor.internals.metrics.StreamsMetricsImpl.maybeMeasureLatency(StreamsMetricsImpl.java:809)        at org.apache.kafka.streams.processor.internals.StreamTask.process(StreamTask.java:731)
        at org.apache.kafka.streams.processor.internals.TaskManager.process(TaskManager.java:1296)        at org.apache.kafka.streams.processor.internals.StreamThread.runOnce(StreamThread.java:784)
        at org.apache.kafka.streams.processor.internals.StreamThread.runLoop(StreamThread.java:604)
        at org.apache.kafka.streams.processor.internals.StreamThread.run(StreamThread.java:576)

        at org.apache.kafka.streams.processor.internals.StreamTask.process(StreamTask.java:758)
        at org.apache.kafka.streams.processor.internals.TaskManager.process(TaskManager.java:1296)
        at org.apache.kafka.streams.processor.internals.StreamThread.runOnce(StreamThread.java:784)
        at org.apache.kafka.streams.processor.internals.StreamThread.runLoop(StreamThread.java:604)
        at org.apache.kafka.streams.processor.internals.StreamThread.run(StreamThread.java:576)
Caused by: java.util.ConcurrentModificationException: null
        at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1043)
        at java.base/java.util.ArrayList$Itr.next(ArrayList.java:997)
        at us.dot.its.jpo.conflictmonitor.monitor.models.assessments.LaneDirectionOfTravelAggregator.add(LaneDirectionOfTravelAggregator.java:32)
        at us.dot.its.jpo.conflictmonitor.monitor.topologies.assessments.LaneDirectionOfTravelAssessmentTopology.lambda$buildTopology$1(LaneDirectionOfTravelAssessmentTopology.java:130)       
        at org.apache.kafka.streams.kstream.internals.KStreamAggregate$KStreamAggregateProcessor.process(KStreamAggregate.java:119)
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

