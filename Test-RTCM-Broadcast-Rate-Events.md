# Test for RTCM Broadcast Rate Events

Note that the required broadcast rate for legacy message types, for example message types between 1004-1033, and MSM message types > 1071, is different.

Refer to:

* [RTCM 3 message cheat sheet: description of common message types](https://www.use-snip.com/kb/knowledge-base/an-rtcm-message-cheat-sheet/)

* [CTI-4501 Connected Intersections Implementation Guide (pdf)](https://www.ite.org/ITEORG/assets/File/Standards/CTI%204501v0101.pdf) - See section 4.3.3.5.2.2 Minimum RTCM Corrections Broadcast Frequency.

## Output Topic

Broadcast Rate Events are output to:

`topic.CmRtcmBroadcastRateEvents`

# 1. Legacy message types

## Inputs

A series of RTCMs that runs for about 30 seconds containing message types 1004, 1005, and 1033 sent starting at a rate slower than the requirement, 0.5 Hz, and increasing to a rate faster than the requirement, 2 Hz.

## Test Script

[RTCM-BroadcastRate.csv](https://raw.githubusercontent.com/neaeraconsulting/jpo-conflictmonitor/refs/heads/rtcm-events/jpo-conflictmonitor/scripts/IntegrationTestScripts/RTCM-BroadcastRate.csv)

## Expected Output

Several Broadcast Rate Events with low and high rates.

## Actual Output

Several events similar to:

```
Key: {"rsuId":"172.19.0.1","stationId":2432}
```

```json
{
    "eventGeneratedAt": 1767915674462,
    "eventType": "RtcmBroadcastRate",
    "intersectionID": -1,
    "roadRegulatorID": -1,
    "topicName": "topic.ProcessedRtcm",
    "source": "172.19.0.1",
    "timePeriod": {
        "beginTimestamp": 1767915660000,
        "endTimestamp": 1767915670000
    },
    "numberOfMessages": 5,
    "stationId": 2432
}
```

```json
{
    "eventGeneratedAt": 1767915685071,
    "eventType": "RtcmBroadcastRate",
    "intersectionID": -1,
    "roadRegulatorID": -1,
    "topicName": "topic.ProcessedRtcm",
    "source": "172.19.0.1",
    "timePeriod": {
        "beginTimestamp": 1767915670000,
        "endTimestamp": 1767915680000
    },
    "numberOfMessages": 14,
    "stationId": 2432
}
```


# 2. MSM message types


## Inputs

A series of RTCMs that include MSM4 message types (1074) sent at a rate slower than the requirement, 0.5 Hz, and increasing to a rate faster than the requirement, 20 Hz.

## Test Script

[RTCM-BroadcastRate-MSM.csv](https://raw.githubusercontent.com/neaeraconsulting/jpo-conflictmonitor/refs/heads/rtcm-events/jpo-conflictmonitor/scripts/IntegrationTestScripts/RTCM-BroadcastRate-msm.csv)

## Expected Output

Several Broadcast Rate Events with low and high rates.

## Actual Output

Several events similar to:

```
Key: {"rsuId":"172.19.0.1","stationId":2432}
```

```json
{
    "eventGeneratedAt": 1767916664956,
    "eventType": "RtcmBroadcastRate",
    "intersectionID": -1,
    "roadRegulatorID": -1,
    "topicName": "topic.ProcessedRtcm",
    "source": "172.19.0.1",
    "timePeriod": {
        "beginTimestamp": 1767916650000,
        "endTimestamp": 1767916660000
    },
    "numberOfMessages": 5,
    "stationId": 2432
}
```

```json
{
    "eventGeneratedAt": 1767916675591,
    "eventType": "RtcmBroadcastRate",
    "intersectionID": -1,
    "roadRegulatorID": -1,
    "topicName": "topic.ProcessedRtcm",
    "source": "172.19.0.1",
    "timePeriod": {
        "beginTimestamp": 1767916660000,
        "endTimestamp": 1767916670000
    },
    "numberOfMessages": 167,
    "stationId": 2432
}
```



