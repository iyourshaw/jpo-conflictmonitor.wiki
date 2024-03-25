# Test for SPAT Time Change Details Events

## Output Topic


## Inputs
* SPATs containing one or more examples of each type of time change event between consecutive SPAT for the same signal group and event;
  * minEndTime decreasing
  * maxEndTime increasing
  * PROTECTED_CLEARANCE event state with minEndTime not eqaual to maxEndTime
  * PROTECTED_CLEARANCE event state with decreasing/increrasing minEndTime and maxEndTime

The test SPATS contain time change events for signal groups 2, 4 and 6.

## Test Script

[Script: SPAT_TimeChangeDetails.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/SPAT_TimeChangeDetails.csv)


[SPAT Data: SPATData_TimeChangeDetailsEvents.jsonl](SPATData/SPATData_TimeChangeDetailsEvents.jsonl)

## Expected Output
One or several events for each type of time change detail.

## Actual Output
17 events similar to:
```
Topic: topic.CmSpatTimeChangeDetailsEvent
Key: 10.11.81.12_null_12109
Offset: 425
Timestamp: 1675460518425
Value: {
    "eventGeneratedAt":1675460565451,
    "eventType":"TimeChangeDetails",
    "roadRegulatorID":-1,
    "intersectionID":12109,
    "signalGroup":4,
    "firstSpatTimestamp":1675460518425,
    "secondSpatTimestamp":1675460518520,
    "firstTimeMarkType":0,
    "secondTimeMarkType":0,
    "firstConflictingTimemark":1675458312000,
    "secondConflictingTimemark":1675458311000
}
```
All the events are for signal group 4 with "firstTimeMarkType" and "secondTimeMarkType" equal to 0.

## Comments
- There should be some events for signal groups 2 and 6.
- There should be events for both types of time mark (min and max)
- Make "firstTimeMarkType" and "secondTimeMarkType" human readable instead of numeric.
- Should include the name of the event state, eg "PROTECTED_CLEARANCE"
- Consider including the original Spat time marks in addition to the epoch timetamps.
