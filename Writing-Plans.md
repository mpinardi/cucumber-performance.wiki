Cucumber Perf uses configuration files called **Plans** which are parsed using a language called **Salad**.

Plans provide a way to describe multiple performance tests called **Simulations**.
Simulations are the performance/load tests you wish to run and they provide Cucumber Perf with a execution plan.

Each Plan starts with a title line and options description:
```
Plan: Base Line tests
      These are our common base line scenarios.
      Each baseline scenario should be run after major revision.
```
Plans are made up of simulations.
All simulations start with a title which is used to track its progress and contain a optional description.
```
Simulation: Base line 1
            My options description ...
```
There are two types of Simulations supported in Salad and each Plan can contain multiple Simulations.

Plain simulations are simple count based scenarios. These end when the requested total number of threads have been executed.
```
Simulation: Base line 1
```

Timed simulations are scenarios that continue to run until the configured period has expired.
```
Simulation Period: simulation 2 period
                   Optional Description ...
```
These simulation periods require time parameter to be assigned to it.
**Time: 00:15:00**
Description: Time Is the period of time for which this test will run. Time is in the format of HH:mm:ss.

There are two more options that can affect this simulation execution ramp up and ramp down.
**RampUp: 00:01:00**
Description: Ramp Up is the period of time for the cucumber perf to build up to the total number of running threads(runners). Ramp up is in the format of HH:mm:ss.

**RampDown: 00:01:00**
Description: Ramp Down is the period of time for cucumber perf to reduce from the total number of running threads(runners) to the end of test execution (0 running threads). Ramp down is in the format of HH:mm:ss.

Example:
```
Simulation Period: simulation 2 period
       .....
#required
Time: 00:00:30
#optional
RampUp: 00:00:10
RampDown: 00:00:10
```
All simulations contain specification for which cucumber features to run.
These specifications are called **Groups**.

A group starts with the the name of a feature to run.
**Group MyFeature.Feature**



## Full example:
Here is an example plan
```
Plan: test
Simulation: simulation 1
Group test.feature
	#slices
	#these values will replace property "value out"
	|value out|
	|changed value 1|
	|changed value 2|
	#number of threads
	Runners: 2
	#total number of threads to run.
	Count: 2
#a optional random wait mean for before thread runs tests.
#thread will wait between +-50% of this mean
RandomWait: 00:00:02

#Will run all groups for the period below
Simulation Period: simulation 2 period
Group test.feature
	|value out|
	|changed value |
		Threads: 5
		#count is ignored in a simulation period
		Count: 1
#run time
Time: 00:00:30
RampUp: 00:00:10
RampDown: 00:00:10
```





