# Tests for CmSignalStateConflictEvents

# 1. Protected Conflict

## Inputs
	
* A SPAT with protected conflict sent every 100 ms.
  * ProtectedMovementAllowed [2,6]
  * StopAndRemain [4]
* A MAP at the same intersection sent every 1000 ms.

## Test Script
[Script-SignalStateConflict-Protected.csv]([IntegrationTestScripts](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts)/Script-SignalStateConflict-Protected.csv)

## Output Topic
  
## Expected Output
Several State Conflict Events

## Actual Output
Several events like
```
Topic: topic.CmSignalStateConflictEvents
Key: {"rsuId":"10.11.81.12","intersectionId":12109}
Offset: 1006
Timestamp: 1675210810518
Value: 
{
	"eventGeneratedAt": 1675210810990,
	"eventType": "SignalStateConflict",
	"timestamp": 1675210810502,
	"roadRegulatorID": -1,
	"intersectionID": 12109,
	"conflictType": "PROTECTED_MOVEMENT_ALLOWED",
	"firstConflictingSignalGroup": 2,
	"firstConflictingSignalState": "PROTECTED_MOVEMENT_ALLOWED",
	"secondConflictingSignalGroup": 6,
	"secondConflictingSignalState": "PROTECTED_MOVEMENT_ALLOWED"
}

```


## Comments
- Should represent conflicts with array, not "first", "second" properties.

# 2. Permissive Conflict

## Inputs
	
* MAP
* A SPAT with conflicting permissive movements.
  * PermissiveMovementAllowed [2,4,6]

## Test Script
[Script-SignalStateConflict-Permissive.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/Script-SignalStateConflict-Permissive.csv)

## Expected Output
Signal State Conflict Events for each SPAT sent

## Actual Output
No Events


## Comments
Negative result

# 3. No Conflict
TODO

## Inputs

## Test Script

## Expected Output

## Actual Output

## Comments
Pass

