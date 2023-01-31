# Tests for CmSignalStateConflictEvents

# 1. Protected Conflict

## Inputs
	
* MAP
* A SPAT with protected conflict.
  * ProtectedMovementAllowed [2,6]
  * StopAndRemain [4]

### Test Data Files
* SPAT_ProtectedMovementAllowed.json

## Output Topic
  
## Expected Output
A Signal State Conflict Event

## Actual Output
```json
{
	"eventGeneratedAt": 1674853451519,
	"eventType": "SignalStateConflict",
	"timestamp": 1674853449174,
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

### Test Data Files
SPAT_PermissiveMovementAllowed_AllDirections.json

## Expected Output
A Signal State Conflict Event

## Actual Output
No Event


## Comments
Negative result