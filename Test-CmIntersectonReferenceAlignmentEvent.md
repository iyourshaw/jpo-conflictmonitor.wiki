# Intersection Reference Alignment Event/Notification

## Inputs
At same intersection:
* MAP, send interval 1000 ms
* SPAT, send interval 100 ms

### Test Data Files
* 10.11.81.12_MAPlist.csv
* 10.11.81.12_SPATlist.csv

## Expected Output
No event.

## Actual Output
```json
{
	"eventGeneratedAt": 1674774815345,
	"eventType": "IntersectionReferenceAlignment",
	"sourceID": "{\"rsuId\":\"10.11.81.12\",\"intersectionId\":12109}",
	"timestamp": 1674774789174,
	"spatRoadRegulatorIds": [],
	"spatIntersectionIds": [
		12109
	]
}
```

A notification was also sent for every event
```json
{
	"notificationGeneratedAt": 1674772560773,
	"notificationType": "IntersectionReferenceAlignmentNotification",
	"notificationText": "Intersection Reference Alignment Notification, generated because corresponding intersection reference alignment event was generated.",
	"notificationHeading": "Intersection Reference Alignment",
	"event": {
		"eventGeneratedAt": 1674772560755,
		"eventType": "IntersectionReferenceAlignment",
		"sourceID": "{\"rsuId\":\"10.11.81.12\",\"intersectionId\":12109}",
		"timestamp": 1674771609174,
		"spatRoadRegulatorIds": [],
		"spatIntersectionIds": [
			12109
		]
	}
}
```


## Comments
- Source ID should be RSU ID
- mapIntersectionIds should be present.  Empty mapRoadRegulatorIds array expected.
- Add checks to unit tests
- - Notifications should not be generated for every event.