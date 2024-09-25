# Illegal SPaT Transition Events and Notifications

## Inputs
A few seconds of  ProcessedSpat data for an intersection that transitions from:

```
ProtectedClearance [1,3]
StopAndRemain [2,4,5,7,8]
ProtectedMovementAllowed [6]
```
to
```
StopAndRemain [1,3,4,5,6,7,8]
ProtectedMovementAllowed [2]
```

 Signal groups are indicated in brackets [].

The transition for signal group 6 is illegal: `Protected Movement Allowed` (green) -> `Stop And Remain` (red) without passing through `Protected Clearance` (yellow).

When the script is run repeatedly, the reverse transition occurs and has an additional illegal transition for signal group 2 from `Protected Movement Allowed` -> `Stop And Remain`.

## Test Script
SPAT_IllegalTransition.csv

## Output Topics
* topic.CmSpatTransitionEvent
* topic.CmSpatTransitionNotification

## Expected Output
### Events




### Notifications



## Comments
For testing, the debug flag, `spat.transition.debug` can be set to `true` to view all SPAT transitions, including legal ones, in the application log.
