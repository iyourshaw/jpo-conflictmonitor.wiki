# Intersection Reference Alignment Event/Notification

## Inputs
One MAP and several SPATs with matching RSU IP, intersection IDs, and road regulator IDs.
SPAT send interval 100 ms.

### Test Data Files
[Script-SPAT-MAP.csv](IntegrationTestScripts/Script-SPAT-MAP.csv)

## Output Topic
topic.CmIntersectionReferenceAlignmentEvents

## Expected Output
No events.

## Actual Output
Several events like:
```json
Topic: topic.CmIntersectionReferenceAlignmentEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109}
Offset: 128
Timestamp: 1675207572886
Value: 
{
	"eventGeneratedAt": 1675207572900,
	"eventType": "IntersectionReferenceAlignment",
	"sourceID": "{\"rsuId\":\"10.11.81.12\",\"intersectionId\":12109}",
	"timestamp": 1675207572880,
	"spatRoadRegulatorIds": [
		1
	],
	"spatIntersectionIds": [
		12109
	]
}
```



## Comments
- Source ID should be RSU ID
- mapIntersectionIds should be present.  Empty mapRoadRegulatorIds array expected.
- Add checks to unit tests
