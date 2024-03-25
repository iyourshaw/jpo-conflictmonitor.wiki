# Stop Line Stop Events

## Inputs
At the same RSU/intersection ID:
* MAP every 1000 ms
* SPATs ~every 100 ms, 
  * ProtectedClearance [2,6]
  * StopAndRemain [4]
* BSMs every 100 ms approach the stop line for signal group 4 and stop there for several seconds.

  
# Test Script
[ApproachAndStopAtLine.csv](https://raw.githubusercontent.com/usdot-jpo-ode/jpo-conflictmonitor/develop/jpo-conflictmonitor/scripts/IntegrationTestScripts/ApproachAndStopAtLine.csv)

[[/images/IntegrationTestScripts/SignalStopEventTest.png|BSM path approaching and stopping]]

## Output Topic
topic.CmStopLineStopEvent

## Expected Output
One Signal Stop Event including the signal state 'Stop And Remain', within 30 seconds

## Actual Output
No Signal Stop Events, although a message on CmBsmEvents is produced.

## Comments
- Event expected
- This script sometimes produces 2 "Lane Direction of Travel" events. Only one of those exptected.