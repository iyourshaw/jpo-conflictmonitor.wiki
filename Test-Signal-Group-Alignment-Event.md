# Signal Group Alignment Event

## Inputs
At Same Intersectionm, with matching signal groups:
* MAP, send interval 1000 ms
* SPAT, send interval 100 ms

### Test Data Files
* 10.11.81.12_MAPlist.csv
* 10.11.81.12_SPATlist.csv

## Output Topic

## Expected Output
No Event

## Actual Output
```json
{
	"eventGeneratedAt": 1674774815345,
	"eventType": "SignalGroupAlignment",
	"sourceID": "{\"rsuId\":\"10.11.81.12\",\"intersectionId\":12109}",
	"timestamp": 1674774789174,
	"spatSignalGroupIds": [
		2,
		4,
		6
	],
	"mapSignalGroupIds": []
}
```



## Comments
- Source ID should be RSU ID
- Map signal group ids should be present
- Add checks to unit tests
