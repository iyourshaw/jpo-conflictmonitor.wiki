# Test for RTCM Minimum Data Events

Note: RTCM Minimum Data Events can be configured to enable aggregation using the `rtcm.validation.aggregateMinimumDataEvents` configuration setting, or the `ENABLE_AGGREGATE_RTCM_MINIMUM_DATA_EVENTS` environment variable.  If aggregation is enabled, events will be delayed by up to the configured `aggregation.interval`, which is 60 seconds by default.

## Output Topics

If aggregation is enabled, events are output to:
* `topic.CmRtcmMinimumDataEventAggregation`

If aggregation is disabled, events are output to:
* `topic.CmRtcmMinimumDataEvents`

The GeoJSON Converter produces ProcessedRtcm messages on `topic.ProcessedRtcm` in both cases.

# 1. Invalid RTCM with Missing CTI-4501-required Elements

## Inputs
Ten RTCM messages with the `DF_FullPositionVector.utcTime` timestamp field that is required by CTI-4501 missing.

## Test Script
[Script: RTCM-MinData-invalid.csv](https://raw.githubusercontent.com/neaeraconsulting/jpo-conflictmonitor/refs/heads/rtcm-events/jpo-conflictmonitor/scripts/IntegrationTestScripts/RTCM-MinData-invalid.csv)

## Without Aggregation

### Expected Output
Ten Minimum Data Events and corresponding ProcessedRtcms.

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

with 10 corresponding messages on `topic.ProcessedRtcm` like:

```json
{
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [
            -111.50943489999999,
            40.660336000000001
        ]
    },
    "properties": {
        "schemaVersion": 1,
        "messageType": "RTCM",
        "odeReceivedAt": "2025-12-29T06:21:32.951Z",
        "originIp": "172.18.0.1",
        "asn1": "001C6D26444028D2D4B29BC25EC0C12C418D300133ED980037BDD1A80C6358121DD4E499FFC6712E91F0D10F4C00F90266005105115939553131053951153939048081393D391400003551492535093114810531313D64513985D880D4B8D0D080BC8109BDBDD080D4B8D0D0023197E4",
        "msgCnt": 100,
        "rev": "rtcmRev3",
        "longitude": -111.50943489999999,
        "latitude": 40.660336000000001,
        "elevation": 2063.0,
        "messageTypes": [
            1005,
            1033
        ],
        "stationId": 2432,
        "messages": [
            {
                "hex": "D300133ED980037BDD1A80C6358121DD4E499FFC6712E91F0D",
                "decodedMessage": {
                    "class": "RTCM3",
                    "device": "stdin",
                    "type": 1005,
                    "length": 19,
                    "station_id": 2432,
                    "system": [
                        "GPS",
                        "GLONASS"
                    ],
                    "refstation": true,
                    "sro": false,
                    "x": -1776533.4842000001,
                    "y": -4507816.0049999999,
                    "z": 4133882.4465999999
                }
            },
            {
                "hex": "D3003E409980144144564E554C4C414E54454E4E4120204E4F4E4500000D5452494D424C4520414C4C4F59144E617620352E3434202F20426F6F7420352E3434008C65F9",
                "decodedMessage": {
                    "class": "RTCM3",
                    "device": "stdin",
                    "type": 1033,
                    "length": 62,
                    "station_id": 2432,
                    "desc": "ADVNULLANTENNA  NONE",
                    "setup_id": 0,
                    "serial": "",
                    "receiver": "TRIMBLE ALLOY",
                    "firmware": "Nav 5.44 / Bo"
                }
            }
        ],
        "validationMessages": [
            {
                "message": "CTI-4501 conformance issue: anchorPoint (DF_FullPositionVector) 'utcTime' field: DDateTime is missing."
            }
        ],
        "cti4501Conformant": false
    }
}
```

### Comments

## With Aggregation
TODO

# 2. Valid RTCM

## Inputs
Two RTCM messages with no missing elements.

## Test Script
[Script: RTCM-MinData-valid.csv](https://raw.githubusercontent.com/neaeraconsulting/jpo-conflictmonitor/refs/heads/rtcm-events/jpo-conflictmonitor/scripts/IntegrationTestScripts/RTCM-MinData-valid.csv)

## With or Without Aggregation

### Expected Output
No events on `topic.CmRtcmMinimumDataEvents` or `topic.CmRtcmMinimumDataEventAggregation`, and 2 ProcessedRtcms indicating no validation issues.

### Actual Output
As expected, no messages on the event topics, but 2 `ProcessedRtcm` messages on `topic.ProcessedRtsm` similar to:

```json
{
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [
            -111.50943489999999,
            40.660336000000001
        ]
    },
    "properties": {
        "schemaVersion": 1,
        "messageType": "RTCM",
        "odeReceivedAt": "2025-12-29T06:14:00.616Z",
        "originIp": "172.18.0.1",
        "asn1": "001C752544C0FEFD2CF78C0FA0D20A34B52CA6F097B0304B10634C004CFB66000DEF746A0318D604877539267FF19C4BA47C3443D3003E409980144144564E554C4C414E54454E4E4120204E4F4E4500000D5452494D424C4520414C4C4F59144E617620352E3434202F20426F6F7420352E3434008C65F9",
        "msgCnt": 84,
        "rev": "rtcmRev3",
        "utcTime": 1766988840616,
        "longitude": -111.50943489999999,
        "latitude": 40.660336000000001,
        "elevation": 2063.0,
        "messageTypes": [
            1005,
            1033
        ],
        "stationId": 2432,
        "messages": [
            {
                "hex": "D300133ED980037BDD1A80C6358121DD4E499FFC6712E91F0D",
                "decodedMessage": {
                    "class": "RTCM3",
                    "device": "stdin",
                    "type": 1005,
                    "length": 19,
                    "station_id": 2432,
                    "system": [
                        "GPS",
                        "GLONASS"
                    ],
                    "refstation": true,
                    "sro": false,
                    "x": -1776533.4842000001,
                    "y": -4507816.0049999999,
                    "z": 4133882.4465999999
                }
            },
            {
                "hex": "D3003E409980144144564E554C4C414E54454E4E4120204E4F4E4500000D5452494D424C4520414C4C4F59144E617620352E3434202F20426F6F7420352E3434008C65F9",
                "decodedMessage": {
                    "class": "RTCM3",
                    "device": "stdin",
                    "type": 1033,
                    "length": 62,
                    "station_id": 2432,
                    "desc": "ADVNULLANTENNA  NONE",
                    "setup_id": 0,
                    "serial": "",
                    "receiver": "TRIMBLE ALLOY",
                    "firmware": "Nav 5.44 / Bo"
                }
            }
        ],
        "validationMessages": [
        ],
        "cti4501Conformant": true
    }
}
```

