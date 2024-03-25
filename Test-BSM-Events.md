# Integration Test for BSM Events

## Inputs
A series of BSMs

## Test Script
[Script-BSMs.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/Script-BSMs.csv)

[[/images/IntegrationTestScripts/BSMs.png|BSM path]]


## Output Kafka Topic
topic.CMBsmEvents

## Expected Output
One BsmEvent produced on the topic within 30 seconds.

## Actual Output
```
Key: null_E6A99808
Offset: 0
Timestamp: 1675203469059
Value: 
{
	"startingBsm":{"metadata":{"bsmSource":"RV","logFileName":"","recordType":"bsmTx","securityResultCode":"success","receivedMessageDetails":{"locationData":{"latitude":"","longitude":"","elevation":"","speed":"","heading":""},"rxSource":"RV"},"payloadType":"us.dot.its.jpo.ode.model.OdeBsmPayload","serialId":{"streamId":"849c3ac6-4747-426f-ae5e-28ac8531b32c","bundleSize":1,"bundleId":0,"recordId":0,"serialNumber":0},"odeReceivedAt":"2023-01-31T22:17:35.874Z","schemaVersion":6,"maxDurationTime":0,"recordGeneratedAt":"","sanitized":false,"odePacketID":"","odeTimStartDateTime":"","originIp":"10.11.81.12"},"payload":{"data":{"coreData":{"msgCnt":1,"id":"E6A99808","secMark":35874,"position":{"latitude":39.588608451868986,"longitude":-105.09114487492754,"elevation":1691.9},"accelSet":{"accelLong":-0.05,"accelYaw":-0.65},"accuracy":{"semiMajor":2,"semiMinor":2,"orientation":0},"transmission":"UNAVAILABLE","speed":22.62,"heading":169.2,"brakes":{"wheelBrakes":{"leftFront":false,"rightFront":false,"unavailable":true,"leftRear":false,"rightRear":false},"traction":"unavailable","abs":"off","scs":"unavailable","brakeBoost":"unavailable","auxBrakes":"unavailable"},"size":{"width":180,"length":480}},"partII":[{"id":"VehicleSafetyExtensions","value":{"pathHistory":{"crumbData":[{"elevationOffset":0.6,"latOffset":-0.0001604,"lonOffset":0.0000387,"timeOffset":0.8},{"elevationOffset":4.3,"latOffset":-0.0011603,"lonOffset":0.000231,"timeOffset":5.6},{"elevationOffset":9.1,"latOffset":-0.0023425,"lonOffset":0.0003834,"timeOffset":11}]},"pathPrediction":{"confidence":80,"radiusOfCurve":-1622.5}}}]},"dataType":"us.dot.its.jpo.ode.plugin.j2735.J2735Bsm"}},
	"endingBsm":{"metadata":{"bsmSource":"RV","logFileName":"","recordType":"bsmTx","securityResultCode":"success","receivedMessageDetails":{"locationData":{"latitude":"","longitude":"","elevation":"","speed":"","heading":""},"rxSource":"RV"},"payloadType":"us.dot.its.jpo.ode.model.OdeBsmPayload","serialId":{"streamId":"849c3ac6-4747-426f-ae5e-28ac8531b32c","bundleSize":1,"bundleId":0,"recordId":0,"serialNumber":0},"odeReceivedAt":"2023-01-31T22:17:38.407Z","schemaVersion":6,"maxDurationTime":0,"recordGeneratedAt":"","sanitized":false,"odePacketID":"","odeTimStartDateTime":"","originIp":"10.11.81.12"},"payload":{"data":{"coreData":{"msgCnt":24,"id":"E6A99808","secMark":38407,"position":{"latitude":39.58778990812441,"longitude":-105.09093294570512,"elevation":1691.9},"accelSet":{"accelLong":-0.05,"accelYaw":-0.65},"accuracy":{"semiMajor":2,"semiMinor":2,"orientation":0},"transmission":"UNAVAILABLE","speed":33.47,"heading":164.1,"brakes":{"wheelBrakes":{"leftFront":false,"rightFront":false,"unavailable":true,"leftRear":false,"rightRear":false},"traction":"unavailable","abs":"off","scs":"unavailable","brakeBoost":"unavailable","auxBrakes":"unavailable"},"size":{"width":180,"length":480}},"partII":[{"id":"VehicleSafetyExtensions","value":{"pathHistory":{"crumbData":[{"elevationOffset":0.6,"latOffset":-0.0001604,"lonOffset":0.0000387,"timeOffset":0.8},{"elevationOffset":4.3,"latOffset":-0.0011603,"lonOffset":0.000231,"timeOffset":5.6},{"elevationOffset":9.1,"latOffset":-0.0023425,"lonOffset":0.0003834,"timeOffset":11}]},"pathPrediction":{"confidence":80,"radiusOfCurve":-1622.5}}}]},"dataType":"us.dot.its.jpo.ode.plugin.j2735.J2735Bsm"}},
	"startingBsmTimestamp":1675203456101,
	"endingBsmTimestamp":1675203458421
}
```

## Comments
- Key will be updated to include RSU IP
