
[SpatBroadcastRate.csv](https://github.com/usdot-jpo-ode/jpo-conflictmonitor/files/13490946/SpatBroadcastRate.csv)
# Test for SPAT Broadcast Rate Events

## Output Topic

## Input Script
[Script: SpatBroadcastRate.csv](IntegrationTestScripts/SpatBroadcastRate.csv)

## Output Topic
topic.CmSpatBroadcastRateEvents

## Expected Output
Several events with both high and low number of messages

## Actual Output
8 events similar to:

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
	"timePeriod": {
		"beginTimestamp": 1675467650000,
		"endTimestamp": 1675467660000
	},
	"numberOfMessages": 120
}

Topic: topic.CmSpatBroadcastRateEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109}
Offset: 62
Timestamp: 1675467664957
Value: 
{
	"eventGeneratedAt": 1675467665338,
	"eventType": "SpatBroadcastRateEvent",
	"topicName": "topic.ProcessedSpat",
	"sourceDeviceId": "10.11.81.12",
	"intersectionId": 12109,
	"timePeriod": {
		"beginTimestamp": 1675467655000,
		"endTimestamp": 1675467665000
	},
	"numberOfMessages": 79
}
```

## Comments



