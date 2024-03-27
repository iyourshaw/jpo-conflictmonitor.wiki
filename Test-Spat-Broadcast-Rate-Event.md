

# Test for SPAT Broadcast Rate Events

## Output Topic

## Input Script
[SPAT_Validation.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/SPAT_Validation.csv)

## Output Topic
topic.CmSpatBroadcastRateEvents

## Expected Output
Several events with both high and low number of messages

## Actual Output
Multiple events similar to:

```

Topic: topic.CmSpatBroadcastRateEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109,"region":-1}
Offset: 22
Timestamp: 1711514144947
Value: 
{
	"eventGeneratedAt":1711514150226,
	"eventType":"SpatBroadcastRate",
	"intersectionID":12109,
	"roadRegulatorID":-1,
	"topicName":"topic.ProcessedSpat",
	"source":"{ rsuId='10.11.81.12', intersectionId='12109', region='-1'}",
	"timePeriod":{
		"beginTimestamp":1711514135000,
		"endTimestamp":1711514145000},
	"numberOfMessages":9
}
% Reached end of topic topic.CmSpatBroadcastRateEvents [0] at offset 23

Topic: topic.CmSpatBroadcastRateEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109,"region":-1}
Offset: 23
Timestamp: 1711514154893
Value: 
{
	"eventGeneratedAt":1711514160301,
	"eventType":"SpatBroadcastRate",
	"intersectionID":12109,
	"roadRegulatorID":-1,
	"topicName":"topic.ProcessedSpat",
	"source":"{ rsuId='10.11.81.12', intersectionId='12109', region='-1'}",
	"timePeriod":{
		"beginTimestamp":1711514145000,
		"endTimestamp":1711514155000},
	"numberOfMessages":143
}
% Reached end of topic topic.CmSpatBroadcastRateEvents [0] at offset 24
```

## Comments



