# Test for MAP Broadcast Rate Events



## Inputs
A series MAPs sent at with an interval varying between 500 ms and increasing to 1500 ms.

## Output Topic
topic.CmMapBroadcastRateEvents

## Test Script

[Script: MAP_Validation.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/MAP_Validation.csv)

## Expected Output
Several events with both low and high numbers of messages.

## Actual Output
10 events similar to:
```
Topic: topic.CmMapBroadcastRateEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109}
Offset: 47
Timestamp: 1675467184847
Value: 
{
	"eventGeneratedAt": 1675467186034,
	"eventType": "MapBroadcastRateEvent",
	"topicName": "topic.ProcessedMap",
	"sourceDeviceId": "10.11.81.12",
	"intersectionId": 12109,
	"timePeriod": {
		"beginTimestamp": 1675467175000,
		"endTimestamp": 1675467185000
	},
	"numberOfMessages": 13
}

Topic: topic.CmMapBroadcastRateEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109}
Offset: 48
Timestamp: 1675467194429
Value: 
{
	"eventGeneratedAt": 1675467196135,
	"eventType": "MapBroadcastRateEvent",
	"topicName": "topic.ProcessedMap",
	"sourceDeviceId": "10.11.81.12",
	"intersectionId": 12109,
	"timePeriod": {
		"beginTimestamp": 1675467185000,
		"endTimestamp": 1675467195000
	},
	"numberOfMessages": 8
}
```

## Comments



