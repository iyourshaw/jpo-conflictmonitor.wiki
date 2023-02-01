# Signal Stop Events

## Inputs
At the same RSU/intersection ID:
* MAP every 1000 ms
* SPATs ~every 100 ms, 
  * ProtectedClearance [2,6]
  * StopAndRemain [4]
* BSms every 100 ms approach the stop line for signal group 4 and stop there for several seconds.

  
# Test Script
[ApproachAndStopAtLine.csv](IntegrationTestScripts/ApproachAndStopAtLine.csv)
[[/images/IntegrationTestScripts/SignalStopEventTest.png|BSM path approaching and stopping]]

## Output Topic

## Expected Output
One Signal Stop Event within 30 seconds

## Actual Output
No Signal Stop Events (although a message on CmBsmEvents is produced)

## Comments
Event expected