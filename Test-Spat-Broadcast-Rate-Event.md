

# Test for SPAT Broadcast Rate Events

## Output Topic

## Input Script
[SpatBroadcastRate.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/SpatBroadcastRate.csv)

## Output Topic
topic.CmSpatBroadcastRateEvents

## Expected Output
Several events with both high and low number of messages

## Actual Output
Multiple events similar to:

```
Topic: topic.CmSpatBroadcastRateEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109}
Offset: 61
Timestamp: 1675467659912
Value: 
{
	"eventGeneratedAt": 1675467660545,
	"eventType": "SpatBroadcastRateEvent",
	"topicName": "topic.ProcessedSpat",
	"sourceDeviceId": "10.11.81.12",
	"intersectionId": 12109,
        "roadRegulatorId": -1,
	"timePeriod": {
		"beginTimestamp": 1675467650000,
		"endTimestamp": 1675467660000
	},
	"numberOfMessages": 50
}
```

## Comments



