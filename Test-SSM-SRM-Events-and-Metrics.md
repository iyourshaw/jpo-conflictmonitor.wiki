# Test for Priority/Preemtion (SSM/SRM) Events and Metrics

Note to run this test, use the following metrics settings in `application.yaml` to get results consistent with those shown here.

```yaml
metrics:
  common:
    interval: 30
    interval-units: SECONDS
    grace-period-ms: 500
    check-interval: 10
    check-interval-units: SECONDS
    retention-time: 1
    retention-time-units: MINUTES
```

## Inputs
One day of actual SSM and SRM data received at several intersections, with timstamps accelerated so the script runs in about 30 seconds.

## Test Data Files
[ssm-srm-example-1.csv](https://github.com/neaeraconsulting/jpo-conflictmonitor/blob/ssm-srm-events/jpo-conflictmonitor/scripts/IntegrationTestScripts/ssm-srm-example-1.csv)

## Output Topics

Priority Preemption Request Events:
* `topic.CmPriorityPreemptionRequestEvent`

Priority Request Fullment Rate Metrics:
* `topic.CmPriorityRequestMetrics`

## Expected Output
A number of messages on the events and metrics topics.

## Actual Output

Here is a summary of the events produced by the script:

| eventGeneratedAt | intersectionID | vehicleId  | requestId | requestSequenceNumber |  status  |
|-----------------:|---------------:|------------|----------:|----------------------:|----------|
| 1763147148337    | 8802           | 312977750  | 1         | 1                     | GRANTED  |
| 1763147149529    | 12114          | 2031825062 | 1         | 1                     | GRANTED  |
| 1763147151090    | 12114          | 2031825062 | 2         | 7                     | GRANTED  |
| 1763147157141    | 12115          | 2031825062 | 3         | 1                     | REJECTED |
| 1763147157411    | 12115          | 2031825062 | 3         | 2                     | REJECTED |
| 1763147157777    | 12115          | 2031825062 | 3         | 3                     | REJECTED |
| 1763147158036    | 12115          | 2031825062 | 3         | 4                     | REJECTED |
| 1763147158390    | 12115          | 2031825062 | 3         | 5                     | REJECTED |
| 1763147158650    | 12115          | 2031825062 | 3         | 9                     | REJECTED |
| 1763147158700    | 12115          | 2031825062 | 3         | 6                     | REJECTED |
| 1763147158998    | 12115          | 2031825062 | 3         | 10                    | REJECTED |
| 1763147159014    | 12115          | 2031825062 | 3         | 7                     | REJECTED |
| 1763147159313    | 12115          | 2031825062 | 3         | 11                    | REJECTED |
| 1763147159332    | 12115          | 2031825062 | 3         | 8                     | REJECTED |
| 1763147159569    | 12115          | 2031825062 | 3         | 12                    | REJECTED |
| 1763147159834    | 12115          | 2031825062 | 3         | 13                    | REJECTED |
| 1763147160088    | 12115          | 2031825062 | 3         | 14                    | REJECTED |
| 1763147160340    | 12115          | 2031825062 | 3         | 15                    | REJECTED |
| 1763147160564    | 12115          | 2031825062 | 3         | 16                    | REJECTED |
| 1763147160872    | 12115          | 2031825062 | 3         | 17                    | REJECTED |
| 1763147161127    | 12115          | 2031825062 | 3         | 18                    | REJECTED |
| 1763147161395    | 12115          | 2031825062 | 3         | 19                    | REJECTED |
| 1763147161759    | 12115          | 2031825062 | 3         | 20                    | REJECTED |
| 1763147162126    | 12115          | 2031825062 | 3         | 21                    | REJECTED |
| 1763147162375    | 12115          | 2031825062 | 3         | 22                    | REJECTED |
| 1763147162743    | 12115          | 2031825062 | 3         | 23                    | REJECTED |
| 1763147163006    | 12115          | 2031825062 | 3         | 24                    | REJECTED |
| 1763147163271    | 12115          | 2031825062 | 3         | 25                    | REJECTED |
| 1763147163632    | 12115          | 2031825062 | 3         | 26                    | REJECTED |
| 1763147163951    | 12115          | 2031825062 | 3         | 27                    | REJECTED |
| 1763147164212    | 12115          | 2031825062 | 3         | 28                    | REJECTED |
| 1763147164574    | 12115          | 2031825062 | 3         | 29                    | REJECTED |
| 1763147164890    | 12115          | 2031825062 | 3         | 30                    | REJECTED |
| 1763147165199    | 12114          | 2031825062 | 4         | 1                     | GRANTED  |
| 1763147166298    | 12114          | 2031825062 | 5         | 5                     | GRANTED  |


And a summary of the metrics produced:

| beginTimestamp | endTimestamp  | intersectionID | requests | granted | fulfillmentRate |
|---------------:|--------------:|---------------:|---------:|--------:|----------------:|
| 1763146860000  | 1763146890000 | 8802           | 1        | 1       | 1.0             |
| 1763146890000  | 1763146920000 | 12114          | 4        | 4       | 1.0             |
| 1763146890000  | 1763146920000 | 12115          | 1        | 0       | 0.0             |


Event JSON:

```json
{"eventGeneratedAt":1763147148337,"eventType":"PriorityPreemptionRequest","intersectionID":8802,"roadRegulatorID":-1,"vehicleId":"312977750","vehicleType":"PUBLICTRANSPORT","requestId":1,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":3,"outboundLaneId":17,"requestIngestTime":1763147147548,"responseIngestTime":1763146888735,"requestTimestamp":1763147147548,"timeOfLastResponse":1763146888735,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763147149529,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":1,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":12,"outboundLaneId":7,"requestIngestTime":1763147149262,"responseIngestTime":1763146891155,"requestTimestamp":1763147149262,"timeOfLastResponse":1763146891155,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763147151090,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":2,"requestSequenceNumber":7,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":11,"outboundLaneId":8,"requestIngestTime":1763147150776,"responseIngestTime":1763146896696,"requestTimestamp":1763147150776,"timeOfLastResponse":1763146896696,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763147157141,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147156618,"responseIngestTime":1763146897603,"requestTimestamp":1763147156618,"timeOfLastResponse":1763146897603,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147157411,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":2,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147156920,"responseIngestTime":1763146897906,"requestTimestamp":1763147156920,"timeOfLastResponse":1763146897906,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147157777,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":3,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147157223,"responseIngestTime":1763146898207,"requestTimestamp":1763147157223,"timeOfLastResponse":1763146898207,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147158036,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":4,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147157526,"responseIngestTime":1763146898511,"requestTimestamp":1763147157526,"timeOfLastResponse":1763146898511,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147158390,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":5,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147157828,"responseIngestTime":1763146898813,"requestTimestamp":1763147157828,"timeOfLastResponse":1763146898813,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147158700,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":6,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147158131,"responseIngestTime":1763146899117,"requestTimestamp":1763147158131,"timeOfLastResponse":1763146899117,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147159014,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":7,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147158433,"responseIngestTime":1763146899418,"requestTimestamp":1763147158433,"timeOfLastResponse":1763146899418,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147159332,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":8,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147158734,"responseIngestTime":1763146899721,"requestTimestamp":1763147158734,"timeOfLastResponse":1763146899721,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147158650,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":9,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147159037,"responseIngestTime":1763146900024,"requestTimestamp":1763147159037,"timeOfLastResponse":1763146900024,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147158998,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":10,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147159346,"responseIngestTime":1763146900326,"requestTimestamp":1763147159346,"timeOfLastResponse":1763146900326,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147159313,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":11,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147159643,"responseIngestTime":1763146900628,"requestTimestamp":1763147159643,"timeOfLastResponse":1763146900628,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147159569,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":12,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147159945,"responseIngestTime":1763146900931,"requestTimestamp":1763147159945,"timeOfLastResponse":1763146900931,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147159834,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":13,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147160248,"responseIngestTime":1763146901132,"requestTimestamp":1763147160248,"timeOfLastResponse":1763146901132,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147160088,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":14,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147160450,"responseIngestTime":1763146901335,"requestTimestamp":1763147160450,"timeOfLastResponse":1763146901335,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147160340,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":15,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147160652,"responseIngestTime":1763146901537,"requestTimestamp":1763147160652,"timeOfLastResponse":1763146901537,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147160564,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":16,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147160853,"responseIngestTime":1763146901837,"requestTimestamp":1763147160853,"timeOfLastResponse":1763146901837,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147160872,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":17,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147161156,"responseIngestTime":1763146902140,"requestTimestamp":1763147161156,"timeOfLastResponse":1763146902140,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147161127,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":18,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147161457,"responseIngestTime":1763146902442,"requestTimestamp":1763147161457,"timeOfLastResponse":1763146902442,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147161395,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":19,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147161758,"responseIngestTime":1763146902746,"requestTimestamp":1763147161758,"timeOfLastResponse":1763146902746,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147161759,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":20,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147162061,"responseIngestTime":1763146903046,"requestTimestamp":1763147162061,"timeOfLastResponse":1763146903046,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147162126,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":21,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147162364,"responseIngestTime":1763146903348,"requestTimestamp":1763147162364,"timeOfLastResponse":1763146903348,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147162375,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":22,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147162666,"responseIngestTime":1763146903652,"requestTimestamp":1763147162666,"timeOfLastResponse":1763146903652,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147162743,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":23,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147162969,"responseIngestTime":1763146903954,"requestTimestamp":1763147162969,"timeOfLastResponse":1763146903954,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147163006,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":24,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147163270,"responseIngestTime":1763146904256,"requestTimestamp":1763147163270,"timeOfLastResponse":1763146904256,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147163271,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":25,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147163573,"responseIngestTime":1763146904558,"requestTimestamp":1763147163573,"timeOfLastResponse":1763146904558,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147163632,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":26,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147163876,"responseIngestTime":1763146904861,"requestTimestamp":1763147163876,"timeOfLastResponse":1763146904861,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147163951,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":27,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147164178,"responseIngestTime":1763146905163,"requestTimestamp":1763147164178,"timeOfLastResponse":1763146905163,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147164212,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":28,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147164479,"responseIngestTime":1763146905467,"requestTimestamp":1763147164479,"timeOfLastResponse":1763146905467,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147164574,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":29,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147164783,"responseIngestTime":1763146905768,"requestTimestamp":1763147164783,"timeOfLastResponse":1763146905768,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147164890,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":30,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763147165084,"responseIngestTime":1763146906070,"requestTimestamp":1763147165084,"timeOfLastResponse":1763146906070,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763147165199,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":4,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":2,"outboundLaneId":15,"requestIngestTime":1763147165387,"responseIngestTime":1763146907080,"requestTimestamp":1763147165387,"timeOfLastResponse":1763146907080,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763147166298,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":5,"requestSequenceNumber":5,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":1,"outboundLaneId":16,"requestIngestTime":1763147166398,"responseIngestTime":1763146913837,"requestTimestamp":1763147166398,"timeOfLastResponse":1763146913837,"status":"GRANTED","finalStatus":"GRANTED"}

```

Metrics JSON:

```json
{"key":{"intersectionId":8802,"region":-1,"vehicleType":"PUBLICTRANSPORT"},"name":"PriorityRequest","metricGeneratedAt":1763147148484,"timePeriod":{"beginTimestamp":1763146860000,"endTimestamp":1763146890000},"distinctSrmRequestKeys":[{"intersectionId":8802,"region":-1,"vehicleId":"312977750","requestId":1}],"distinctSsmResponseKeys":[{"intersectionId":8802,"region":-1,"vehicleId":"312977750","requestId":1}],"numberOfGrantedSsmResponses":1,"fulfillmentRate":1.0,"intersectionID":8802,"numberOfDistinctSrmRequests":1}
{"key":{"intersectionId":12114,"region":-1,"vehicleType":"PUBLICTRANSPORT"},"name":"PriorityRequest","metricGeneratedAt":1763147149641,"timePeriod":{"beginTimestamp":1763146890000,"endTimestamp":1763146920000},"distinctSrmRequestKeys":[{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":4},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":1},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":5},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":2}],"distinctSsmResponseKeys":[{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":4},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":1},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":5},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":2}],"numberOfGrantedSsmResponses":4,"fulfillmentRate":1.0,"intersectionID":12114,"numberOfDistinctSrmRequests":4}
{"key":{"intersectionId":12115,"region":-1,"vehicleType":"PUBLICTRANSPORT"},"name":"PriorityRequest","metricGeneratedAt":1763147157204,"timePeriod":{"beginTimestamp":1763146890000,"endTimestamp":1763146920000},"distinctSrmRequestKeys":[{"intersectionId":12115,"region":-1,"vehicleId":"2031825062","requestId":3}],"numberOfGrantedSsmResponses":0,"fulfillmentRate":0.0,"intersectionID":12115,"numberOfDistinctSrmRequests":1}

```


## Comments

Note that SRMs and SSMs are matched by intersection, Vehicle ID, Request ID, and request sequence number to produce events, whereas metrics are aggregated by unique values of intersection, Vehicle ID, and Request ID (not including sequence number) over a configured time period.  











