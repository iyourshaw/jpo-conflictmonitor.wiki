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

45 Events:

```json
{"eventGeneratedAt":1763089128020,"eventType":"PriorityPreemptionRequest","intersectionID":8802,"roadRegulatorID":-1,"vehicleId":"312977750","vehicleType":"PUBLICTRANSPORT","requestId":1,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":3,"outboundLaneId":17,"requestIngestTime":1762806463766,"responseIngestTime":1763089124406,"requestTimestamp":1762806463766,"timeOfLastResponse":1763089124406,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089128037,"eventType":"PriorityPreemptionRequest","intersectionID":8802,"roadRegulatorID":-1,"vehicleId":"312977750","vehicleType":"PUBLICTRANSPORT","requestId":1,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":3,"outboundLaneId":17,"requestIngestTime":1763089124103,"responseIngestTime":1763089124406,"requestTimestamp":1763089124103,"timeOfLastResponse":1763089124406,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089128078,"eventType":"PriorityPreemptionRequest","intersectionID":8802,"roadRegulatorID":-1,"vehicleId":"312977750","vehicleType":"PUBLICTRANSPORT","requestId":1,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":3,"outboundLaneId":17,"requestIngestTime":1763089124204,"responseIngestTime":1763089124406,"requestTimestamp":1763089124204,"timeOfLastResponse":1763089124406,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089128095,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":1,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":12,"outboundLaneId":7,"requestIngestTime":1762806465379,"responseIngestTime":1763089126019,"requestTimestamp":1762806465379,"timeOfLastResponse":1763089126019,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089128097,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":1,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":12,"outboundLaneId":7,"requestIngestTime":1762806465379,"responseIngestTime":1763089126422,"requestTimestamp":1762806465379,"timeOfLastResponse":1763089126422,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089128191,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":2,"requestSequenceNumber":7,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":11,"outboundLaneId":8,"requestIngestTime":1762806466893,"responseIngestTime":1763089127934,"requestTimestamp":1762806466893,"timeOfLastResponse":1763089127934,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089128396,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":2,"requestSequenceNumber":7,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":11,"outboundLaneId":8,"requestIngestTime":1763089127231,"responseIngestTime":1763089127934,"requestTimestamp":1763089127231,"timeOfLastResponse":1763089127934,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089133305,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089133073,"responseIngestTime":1762806472735,"requestTimestamp":1763089133073,"timeOfLastResponse":1762806472735,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089133577,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":2,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089133375,"responseIngestTime":1762806473038,"requestTimestamp":1763089133375,"timeOfLastResponse":1762806473038,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089133782,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":3,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089133678,"responseIngestTime":1762806473339,"requestTimestamp":1763089133678,"timeOfLastResponse":1762806473339,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089134096,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":4,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089133981,"responseIngestTime":1762806473643,"requestTimestamp":1763089133981,"timeOfLastResponse":1762806473643,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089134099,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":4,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089134080,"responseIngestTime":1762806473643,"requestTimestamp":1763089134080,"timeOfLastResponse":1762806473643,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089134360,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":5,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089134283,"responseIngestTime":1762806473945,"requestTimestamp":1763089134283,"timeOfLastResponse":1762806473945,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089134604,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":6,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089134586,"responseIngestTime":1762806474249,"requestTimestamp":1763089134586,"timeOfLastResponse":1762806474249,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089134956,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":7,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089134888,"responseIngestTime":1762806474550,"requestTimestamp":1763089134888,"timeOfLastResponse":1762806474550,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089135198,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":8,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089135189,"responseIngestTime":1762806474853,"requestTimestamp":1763089135189,"timeOfLastResponse":1762806474853,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089135554,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":9,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089135492,"responseIngestTime":1762806475156,"requestTimestamp":1763089135492,"timeOfLastResponse":1762806475156,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089135895,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":10,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089135801,"responseIngestTime":1762806475458,"requestTimestamp":1763089135801,"timeOfLastResponse":1762806475458,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089136146,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":11,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089136098,"responseIngestTime":1762806475760,"requestTimestamp":1763089136098,"timeOfLastResponse":1762806475760,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089136431,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":12,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089136400,"responseIngestTime":1762806476063,"requestTimestamp":1763089136400,"timeOfLastResponse":1762806476063,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089136738,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":13,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089136703,"responseIngestTime":1762806476264,"requestTimestamp":1763089136703,"timeOfLastResponse":1762806476264,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089136793,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":13,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089136703,"responseIngestTime":1763089136803,"requestTimestamp":1763089136703,"timeOfLastResponse":1763089136803,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089136981,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":14,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089136905,"responseIngestTime":1762806476467,"requestTimestamp":1763089136905,"timeOfLastResponse":1762806476467,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089137141,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":15,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089137107,"responseIngestTime":1762806476669,"requestTimestamp":1763089137107,"timeOfLastResponse":1762806476669,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089137304,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":16,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089137308,"responseIngestTime":1762806476969,"requestTimestamp":1763089137308,"timeOfLastResponse":1762806476969,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089137637,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":17,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089137611,"responseIngestTime":1762806477272,"requestTimestamp":1763089137611,"timeOfLastResponse":1762806477272,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089137936,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":18,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089137912,"responseIngestTime":1762806477574,"requestTimestamp":1763089137912,"timeOfLastResponse":1762806477574,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089138274,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":19,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089138213,"responseIngestTime":1762806477878,"requestTimestamp":1763089138213,"timeOfLastResponse":1762806477878,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089138523,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":20,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089138516,"responseIngestTime":1762806478178,"requestTimestamp":1763089138516,"timeOfLastResponse":1762806478178,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089138878,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":21,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089138819,"responseIngestTime":1762806478480,"requestTimestamp":1763089138819,"timeOfLastResponse":1762806478480,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089139133,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":22,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089139121,"responseIngestTime":1762806478784,"requestTimestamp":1763089139121,"timeOfLastResponse":1762806478784,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089139483,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":23,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089139424,"responseIngestTime":1762806479086,"requestTimestamp":1763089139424,"timeOfLastResponse":1762806479086,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089139484,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":23,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089139524,"responseIngestTime":1762806479086,"requestTimestamp":1763089139524,"timeOfLastResponse":1762806479086,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089139791,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":24,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089139725,"responseIngestTime":1762806479388,"requestTimestamp":1763089139725,"timeOfLastResponse":1762806479388,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089139791,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":24,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089139826,"responseIngestTime":1762806479388,"requestTimestamp":1763089139826,"timeOfLastResponse":1762806479388,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089140034,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":25,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089140028,"responseIngestTime":1762806479690,"requestTimestamp":1763089140028,"timeOfLastResponse":1762806479690,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089140380,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":26,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089140331,"responseIngestTime":1762806479993,"requestTimestamp":1763089140331,"timeOfLastResponse":1762806479993,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089140438,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":26,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089140433,"responseIngestTime":1762806479993,"requestTimestamp":1763089140433,"timeOfLastResponse":1762806479993,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089140655,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":27,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089140633,"responseIngestTime":1762806480295,"requestTimestamp":1763089140633,"timeOfLastResponse":1762806480295,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089140939,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":28,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089140934,"responseIngestTime":1762806480599,"requestTimestamp":1763089140934,"timeOfLastResponse":1762806480599,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089141239,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":29,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089141238,"responseIngestTime":1762806480900,"requestTimestamp":1763089141238,"timeOfLastResponse":1762806480900,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089141591,"eventType":"PriorityPreemptionRequest","intersectionID":12115,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":3,"requestSequenceNumber":30,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":5,"outboundLaneId":15,"requestIngestTime":1763089141539,"responseIngestTime":1762806481202,"requestTimestamp":1763089141539,"timeOfLastResponse":1762806481202,"status":"REJECTED","finalStatus":"REJECTED"}
{"eventGeneratedAt":1763089141903,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":4,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":2,"outboundLaneId":15,"requestIngestTime":1763089141842,"responseIngestTime":1762806482212,"requestTimestamp":1763089141842,"timeOfLastResponse":1762806482212,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089141904,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":4,"requestSequenceNumber":1,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":2,"outboundLaneId":15,"requestIngestTime":1763089141944,"responseIngestTime":1762806482212,"requestTimestamp":1763089141944,"timeOfLastResponse":1762806482212,"status":"GRANTED","finalStatus":"GRANTED"}
{"eventGeneratedAt":1763089142862,"eventType":"PriorityPreemptionRequest","intersectionID":12114,"roadRegulatorID":-1,"vehicleId":"2031825062","vehicleType":"PUBLICTRANSPORT","requestId":5,"requestSequenceNumber":5,"priorityRequestType":"PRIORITYREQUEST","inboundLaneId":1,"outboundLaneId":16,"requestIngestTime":1763089142853,"responseIngestTime":1762806488969,"requestTimestamp":1763089142853,"timeOfLastResponse":1762806488969,"status":"GRANTED","finalStatus":"GRANTED"}

```

and 3 metrics:

```json
{"key":{"intersectionId":12114,"region":-1,"vehicleType":"PUBLICTRANSPORT"},"name":"PriorityRequest","metricGeneratedAt":1763089128341,"timePeriod":{"beginTimestamp":1763089110000,"endTimestamp":1763089140000},"distinctSrmRequestKeys":[{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":1},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":2}],"distinctSsmResponseKeys":[{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":1},{"intersectionId":12114,"region":-1,"vehicleId":"2031825062","requestId":2}],"fulfillmentRate":1.0,"numberOfGrantedSsmResponses":2,"intersectionID":12114,"numberOfDistinctSrmRequests":2}
{"key":{"intersectionId":12115,"region":-1,"vehicleType":"PUBLICTRANSPORT"},"name":"PriorityRequest","metricGeneratedAt":1763089133472,"timePeriod":{"beginTimestamp":1763089110000,"endTimestamp":1763089140000},"distinctSrmRequestKeys":[{"intersectionId":12115,"region":-1,"vehicleId":"2031825062","requestId":3}],"fulfillmentRate":0.0,"numberOfGrantedSsmResponses":0,"intersectionID":12115,"numberOfDistinctSrmRequests":1}
{"key":{"intersectionId":8802,"region":-1,"vehicleType":"PUBLICTRANSPORT"},"name":"PriorityRequest","metricGeneratedAt":1763089128213,"timePeriod":{"beginTimestamp":1763089110000,"endTimestamp":1763089140000},"distinctSrmRequestKeys":[{"intersectionId":8802,"region":-1,"vehicleId":"312977750","requestId":1}],"distinctSsmResponseKeys":[{"intersectionId":8802,"region":-1,"vehicleId":"312977750","requestId":1}],"fulfillmentRate":1.0,"numberOfGrantedSsmResponses":1,"intersectionID":8802,"numberOfDistinctSrmRequests":1}
```


## Comments

Note that SRMs and SSMs are matched by intersection, Vehicle ID, Request ID, and request sequence number to produce events, whereas metrics are aggregated from unique values of intersection and request ID over a configured time period.  

Here is a summary of the events produced by the script:

| eventGeneratedAt | intersectionID | vehicleId  | requestId | requestSequenceNumber |  status  |
|-----------------:|---------------:|------------|----------:|----------------------:|----------|
| 1763089128020    | 8802           | 312977750  | 1         | 1                     | GRANTED  |
| 1763089128037    | 8802           | 312977750  | 1         | 1                     | GRANTED  |
| 1763089128078    | 8802           | 312977750  | 1         | 1                     | GRANTED  |
| 1763089128095    | 12114          | 2031825062 | 1         | 1                     | GRANTED  |
| 1763089128097    | 12114          | 2031825062 | 1         | 1                     | GRANTED  |
| 1763089128191    | 12114          | 2031825062 | 2         | 7                     | GRANTED  |
| 1763089128396    | 12114          | 2031825062 | 2         | 7                     | GRANTED  |
| 1763089133305    | 12115          | 2031825062 | 3         | 1                     | REJECTED |
| 1763089133577    | 12115          | 2031825062 | 3         | 2                     | REJECTED |
| 1763089133782    | 12115          | 2031825062 | 3         | 3                     | REJECTED |
| 1763089134096    | 12115          | 2031825062 | 3         | 4                     | REJECTED |
| 1763089134099    | 12115          | 2031825062 | 3         | 4                     | REJECTED |
| 1763089134360    | 12115          | 2031825062 | 3         | 5                     | REJECTED |
| 1763089134604    | 12115          | 2031825062 | 3         | 6                     | REJECTED |
| 1763089134956    | 12115          | 2031825062 | 3         | 7                     | REJECTED |
| 1763089135198    | 12115          | 2031825062 | 3         | 8                     | REJECTED |
| 1763089135554    | 12115          | 2031825062 | 3         | 9                     | REJECTED |
| 1763089135895    | 12115          | 2031825062 | 3         | 10                    | REJECTED |
| 1763089136146    | 12115          | 2031825062 | 3         | 11                    | REJECTED |
| 1763089136431    | 12115          | 2031825062 | 3         | 12                    | REJECTED |
| 1763089136738    | 12115          | 2031825062 | 3         | 13                    | REJECTED |
| 1763089136793    | 12115          | 2031825062 | 3         | 13                    | REJECTED |
| 1763089136981    | 12115          | 2031825062 | 3         | 14                    | REJECTED |
| 1763089137141    | 12115          | 2031825062 | 3         | 15                    | REJECTED |
| 1763089137304    | 12115          | 2031825062 | 3         | 16                    | REJECTED |
| 1763089137637    | 12115          | 2031825062 | 3         | 17                    | REJECTED |
| 1763089137936    | 12115          | 2031825062 | 3         | 18                    | REJECTED |
| 1763089138274    | 12115          | 2031825062 | 3         | 19                    | REJECTED |
| 1763089138523    | 12115          | 2031825062 | 3         | 20                    | REJECTED |
| 1763089138878    | 12115          | 2031825062 | 3         | 21                    | REJECTED |
| 1763089139133    | 12115          | 2031825062 | 3         | 22                    | REJECTED |
| 1763089139483    | 12115          | 2031825062 | 3         | 23                    | REJECTED |
| 1763089139484    | 12115          | 2031825062 | 3         | 23                    | REJECTED |
| 1763089139791    | 12115          | 2031825062 | 3         | 24                    | REJECTED |
| 1763089139791    | 12115          | 2031825062 | 3         | 24                    | REJECTED |
| 1763089140034    | 12115          | 2031825062 | 3         | 25                    | REJECTED |
| 1763089140380    | 12115          | 2031825062 | 3         | 26                    | REJECTED |
| 1763089140438    | 12115          | 2031825062 | 3         | 26                    | REJECTED |
| 1763089140655    | 12115          | 2031825062 | 3         | 27                    | REJECTED |
| 1763089140939    | 12115          | 2031825062 | 3         | 28                    | REJECTED |
| 1763089141239    | 12115          | 2031825062 | 3         | 29                    | REJECTED |
| 1763089141591    | 12115          | 2031825062 | 3         | 30                    | REJECTED |
| 1763089141903    | 12114          | 2031825062 | 4         | 1                     | GRANTED  |
| 1763089141904    | 12114          | 2031825062 | 4         | 1                     | GRANTED  |
| 1763089142862    | 12114          | 2031825062 | 5         | 5                     | GRANTED  |



And a summary of the metrics produced:








