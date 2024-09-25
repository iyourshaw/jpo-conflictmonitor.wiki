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

When the script is run repeatedly, the reverse phase transition occurs which has an illegal transition for signal group 2 from `Protected Movement Allowed` -> `Stop And Remain`.

## Test Script
SPAT_IllegalTransition.csv

TODO: Link to the file

## Output Topics
* topic.CmSpatTransitionEvent
* topic.CmSpatTransitionNotification

## Expected Output
### Events

The first run produces one event for signal group 6:

```json
Topic: topic.CmSpatTransitionEvent
Key: {"rsuId":"10.11.81.13","intersectionId":12110,"region":-1,"signalGroup":6}
Offset: 0
Timestamp: 1727290156905
Value: {
	"eventGeneratedAt": 1727290157031,
	"eventType": "IllegalSpatTransition",
	"intersectionID": 12110,
	"roadRegulatorID": -1,
	"source": "10.11.81.13",
	"transition": {
		"firstEvent": {
			"odeReceivedAt": 1727290156800,	"utcTimeStamp": 1727290156800,
			"revision": 0,
			"signalGroup": 6,
			"phaseState": "PROTECTED_MOVEMENT_ALLOWED",
			"startTime": -1,
			"minEndTime": 1727290160742,
			"maxEndTime": 1727290160742
		},
		"secondEvent": {
			"odeReceivedAt": 1727290156905,
			"utcTimeStamp": 1727290156905,
			"revision": 0,
			"signalGroup": 6,
			"phaseState": "STOP_AND_REMAIN",
			"startTime": -1,
			"minEndTime": 1727290158855,
			"maxEndTime": 1727290158855
		}
	}
}
% Reached end of topic topic.CmSpatTransitionEvent [0] at offset 1
```

The second and following runs produce two events:

```json
Topic: topic.CmSpatTransitionEvent
Key: {"rsuId":"10.11.81.13","intersectionId":12110,"region":-1,"signalGroup":2}
Offset: 1
Timestamp: 1727291770320
Value: {
	"eventGeneratedAt": 1727291770734,
	"eventType": "IllegalSpatTransition",
	"intersectionID": 12110,
	"roadRegulatorID": -1,
	"source": "10.11.81.13",
	"transition": {
		"firstEvent": {
			"odeReceivedAt": 1727291152124,
			"utcTimeStamp": 1727291152124,
			"revision": 0,
			"signalGroup": 2,
			"phaseState": "PROTECTED_MOVEMENT_ALLOWED",
			"startTime": -1,
			"minEndTime": 1727291152975,
			"maxEndTime": 1727291162975
		},
		"secondEvent": {
			"odeReceivedAt": 1727291770320,
			"utcTimeStamp": 1727291770320,
			"revision": 0,
			"signalGroup": 2,
			"phaseState": "STOP_AND_REMAIN",
			"startTime": -1,
			"minEndTime": 1727291775261,
			"maxEndTime": 1727291784261
		}
	}
}
% Reached end of topic topic.CmSpatTransitionEvent [0] at offset 2

Topic: topic.CmSpatTransitionEvent
Key: {"rsuId":"10.11.81.13","intersectionId":12110,"region":-1,"signalGroup":6}
Offset: 2
Timestamp: 1727291772442
Value: {
	"eventGeneratedAt": 1727291772564,
	"eventType": "IllegalSpatTransition",
	"intersectionID": 12110,
	"roadRegulatorID": -1,
	"source": "10.11.81.13",
	"transition": {
		"firstEvent": {
			"odeReceivedAt": 1727291772337,
			"utcTimeStamp": 1727291772337,
			"revision": 0,
			"signalGroup": 6,
			"phaseState": "PROTECTED_MOVEMENT_ALLOWED",
			"startTime": -1,
			"minEndTime": 1727291776279,
			"maxEndTime": 1727291776279
		},
		"secondEvent": {
			"odeReceivedAt": 1727291772442,
			"utcTimeStamp": 1727291772442,
			"revision": 0,
			"signalGroup": 6,
			"phaseState": "STOP_AND_REMAIN",
			"startTime": -1,
			"minEndTime": 1727291774392,
			"maxEndTime": 1727291774392
		}
	}
}
% Reached end of topic topic.CmSpatTransitionEvent [0] at offset 3
```

### Notifications

One notification for every event.

First run:

```json
Topic: topic.CmSpatTransitionNotification
Key: {"rsuId":"10.11.81.13","intersectionId":12110,"region":-1,"signalGroup":6}
Offset: 0
Timestamp: 1727290156905
Value: {
	"key": "IllegalSpatTransitionNotification_10.11.81.13_-1_12110_6",
	"notificationGeneratedAt": 1727290157038,
	"notificationType": "IllegalSpatTransitionNotification",
	"notificationText": "An illegal SPaT transition was detected",
	"notificationHeading": "Illegal SPaT Transition",
	"intersectionID": 12110,
	"roadRegulatorID": -1,
	"event": {
		"eventGeneratedAt": 1727290157031,
		"eventType": "IllegalSpatTransition",
		"intersectionID": 12110,
		"roadRegulatorID": -1,
		"source": "10.11.81.13",
		"transition": {
			"firstEvent": {
				"odeReceivedAt": 1727290156800,
				"utcTimeStamp": 1727290156800,
				"revision": 0,
				"signalGroup": 6,
				"phaseState": "PROTECTED_MOVEMENT_ALLOWED",
				"startTime": -1,
				"minEndTime": 1727290160742,
				"maxEndTime": 1727290160742
			},
			"secondEvent": {
				"odeReceivedAt": 1727290156905,
				"utcTimeStamp": 1727290156905,
				"revision": 0,
				"signalGroup": 6,
				"phaseState": "STOP_AND_REMAIN",
				"startTime": -1,
				"minEndTime": 1727290158855,
				"maxEndTime": 1727290158855
			}
		}
	},
	"uniqueId": "IllegalSpatTransitionNotification_10.11.81.13_-1_12110_6"
}
% Reached end of topic topic.CmSpatTransitionNotification [0] at offset 1
```

Second run:

```json
Topic: topic.CmSpatTransitionNotification
Key: {"rsuId":"10.11.81.13","intersectionId":12110,"region":-1,"signalGroup":2}
Offset: 1
Timestamp: 1727291770320
Value: {
	"key": "IllegalSpatTransitionNotification_10.11.81.13_-1_12110_2",
	"notificationGeneratedAt": 1727291770739,
	"notificationType": "IllegalSpatTransitionNotification",
	"notificationText": "An illegal SPaT transition was detected",
	"notificationHeading": "Illegal SPaT Transition",
	"intersectionID": 12110,
	"roadRegulatorID": -1,
	"event": {
		"eventGeneratedAt": 1727291770734,
		"eventType": "IllegalSpatTransition",
		"intersectionID": 12110,
		"roadRegulatorID": -1,
		"source": "10.11.81.13",
		"transition": {
			"firstEvent": {
				"odeReceivedAt": 1727291152124,
				"utcTimeStamp": 1727291152124,
				"revision": 0,
				"signalGroup": 2,
				"phaseState": "PROTECTED_MOVEMENT_ALLOWED",
				"startTime": -1,
				"minEndTime": 1727291152975,
				"maxEndTime": 1727291162975
			},
			"secondEvent": {
				"odeReceivedAt": 1727291770320,
				"utcTimeStamp": 1727291770320,
				"revision": 0,
				"signalGroup": 2,
				"phaseState": "STOP_AND_REMAIN",
				"startTime": -1,
				"minEndTime": 1727291775261,
				"maxEndTime": 1727291784261
			}
		}
	},
	"uniqueId": "IllegalSpatTransitionNotification_10.11.81.13_-1_12110_2"
}
% Reached end of topic topic.CmSpatTransitionNotification [0] at offset 2

Topic: topic.CmSpatTransitionNotification
Key: {"rsuId":"10.11.81.13","intersectionId":12110,"region":-1,"signalGroup":6}
Offset: 2
Timestamp: 1727291772442
Value: {
	"key": "IllegalSpatTransitionNotification_10.11.81.13_-1_12110_6",
	"notificationGeneratedAt": 1727291772564,
	"notificationType": "IllegalSpatTransitionNotification",
	"notificationText": "An illegal SPaT transition was detected",
	"notificationHeading": "Illegal SPaT Transition",
	"intersectionID": 12110,
	"roadRegulatorID": -1,
	"event": {
		"eventGeneratedAt": 1727291772564,
		"eventType": "IllegalSpatTransition",
		"intersectionID": 12110,
		"roadRegulatorID": -1,
		"source": "10.11.81.13",
		"transition": {
			"firstEvent": {
				"odeReceivedAt": 1727291772337,
				"utcTimeStamp": 1727291772337,
				"revision": 0,
				"signalGroup": 6,
				"phaseState": "PROTECTED_MOVEMENT_ALLOWED",
				"startTime": -1,
				"minEndTime": 1727291776279,
				"maxEndTime": 1727291776279
			},
			"secondEvent": {
				"odeReceivedAt": 1727291772442,
				"utcTimeStamp": 1727291772442,
				"revision": 0,
				"signalGroup": 6,
				"phaseState": "STOP_AND_REMAIN",
				"startTime": -1,
				"minEndTime": 1727291774392,
				"maxEndTime": 1727291774392
			}
		}
	},
	"uniqueId": "IllegalSpatTransitionNotification_10.11.81.13_-1_12110_6"
}
% Reached end of topic topic.CmSpatTransitionNotification [0] at offset 3
```

## Comments
For testing, the debug flag, `spat.transition.debug` can be set to `true` to view all SPAT transitions for all signal groups, including legal transitions, in the application log, which produces output similar to:

```
transition detected at timestamp 1727291772337 -> 1727291772442, signal group 1, PROTECTED_CLEARANCE -> STOP_AND_REMAIN 
transition detected at timestamp 1727291772337 -> 1727291772442, signal group 2, STOP_AND_REMAIN -> PROTECTED_MOVEMENT_ALLOWED 
transition detected at timestamp 1727291772337 -> 1727291772442, signal group 3, PROTECTED_CLEARANCE -> STOP_AND_REMAIN 
transition detected at timestamp 1727291772337 -> 1727291772442, signal group 6, PROTECTED_MOVEMENT_ALLOWED -> STOP_AND_REMAIN 

```
