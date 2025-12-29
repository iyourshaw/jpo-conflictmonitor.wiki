# Test for RTCM Minimum Data Events

Note: RTCM Minimum Data Events can be configured to enable aggregation using the `rtcm.validation.aggregateMinimumDataEvents` configuration setting, or the `ENABLE_AGGREGATE_RTCM_MINIMUM_DATA_EVENTS` environment variable.  If aggregation is enabled, events will be delayed by up to the configured `aggregation.interval`, which is 60 seconds by default.

## Output Topics

If aggregation is enabled, events are output to:
* `topic.CmRtcmMinimumDataEventAggregation`

If aggregation is disabled, events are output to:
* `topic.CmRtcmMinimumDataEvents`

# 1. RTCM with Missing Elements

## Inputs
Ten RTCM messages with the `DF_FullPositionVector.utcTime` timestamp field that is required by CTI-4501 missing.

## Test Script
[Script: RTCM-MinData-invalid.csv]()

## Without Aggregation

### Expected Output
Ten Minimum Data Events

### Actual Output

10 events similar to:

```json
{
    "eventGeneratedAt": 1766976052757,
    "eventType": "RtcmMinimumData",
    "intersectionID": -1,
    "roadRegulatorID": -1,
    "source": "172.18.0.1",
    "timePeriod": {
        "beginTimestamp": 1766976050000,
        "endTimestamp": 1766976060000
    },
    "missingDataElements": [
        "CTI-4501 conformance issue: anchorPoint (DF_FullPositionVector) 'utcTime' field: DDateTime is missing. (null)"
    ],
    "stationId": 2432
}
```

### Comments

## With Aggregation
TODO

# 2. Valid MAP

## Inputs
Ten RTCM messages with no missing elements.

## Test Script
[Script: RTCM-MinData-valid.csv]()

## With or Without Aggregation

### Expected Output
No events.

### Actual Output
No Events

