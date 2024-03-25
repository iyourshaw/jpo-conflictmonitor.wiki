# How to Run Test Scripts
_Prerequesites_:

A test machine with:
* Java 21
* Docker
* [Kafkacat/kcat](https://github.com/edenhill/kcat)

Clone this wiki repository to the test machine.

Run the following applications in Docker:
* [ODE](https://github.com/usdot-jpo-ode/jpo-ode)
* [ODE GeoJSON Converter](https://github.com/usdot-jpo-ode/jpo-geojsonconverter)
* [Conflict Monitor](https://github.com/usdot-jpo-ode/jpo-conflictmonitor)
* [Conflict Visualizer](https://github.com/usdot-jpo-ode/jpo-conflictvisualizer)


## Conflict Visualizer

View output in the Conflict Visualizer GUI.


## Use kcat to view kafka topics directly

Optionally, as an alternative to viewing events in the Conflict Visualizer GUI, the command line tool kcat can be used to directly view activity on kafka topics.

Kafa must be mapped to localhost:9092.

Follow the output topic, and optionally the input (OdeJson___) topics, for the test being run.  For example for the "BSM Events" test, the following command follows the input and output topics:

```
$ kafkacat -b localhost:9092 -G group topic.OdeBsmJson topic.CMBsmEvents -f '\nTopic: %t\nKey: %k\nOffset: %o\nTimestamp: %T\nValue: %s\n'
```

## Running Scripts

Run scripts using the command line tool `script-runner-cli.jar` in the `/jpo-conflictmonitor/scripts/IntegrationTestScripts` folder in the 'usdot-jpo-ode/jpo-conflictmonitor' repository.

Example:
```bash
$ cd IntegrationTestScripts
$ java -jar script-runner-cli.jar Script-BSMs.csv
```

View the kcat output to check that the output event was produced.



