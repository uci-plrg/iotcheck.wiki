# IoTCheck Architecture

![iotcheck-architecture](https://user-images.githubusercontent.com/65776676/82939900-dc420f80-9f48-11ea-8a21-76ceb16f65bf.png)

IoTCheck is a framework that we developed to automate the conflict detection between smart home apps.
This figure illustrates the components and workflow of IoTCheck as described in **Section 7** of our paper titled **"Understanding and Automatically Detecting Conflicting Interactions between Smart Home Applications"**. [Please read the paper first](https://github.com/iotuser22/iotcheck/blob/master/README.md) to get a general understanding of IoTCheck before reading this Wiki.

Essentially, IoTCheck is developed using an existing model checker called [Java Pathfinder (JPF)](https://github.com/javapathfinder/jpf-core) that model-checks Java programs (bytecode). When creating IoTCheck, we adapted JPF to also model-check SmartThings smart home apps written in [Groovy](https://groovy-lang.org/). We also built an infrastructure that hooks up the apps with the libraries and drivers needed to run and model-check them.

## IoTCheck Components
IoTCheck has the following main components:

1. [IoTCheck configuration and preprocessing](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Infrastructure#IoTCheck-Configuration-and-Preprocessing),
2. [Groovy compiler](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Groovy),
3. [IoTCheck simulation framework](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Infrastructure#IoTCheck-Simulation-Framework),
4. [IoTCheck monitor](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-JPF#IoTCheck-Monitor), and
5. [JPF with Groovy and IoTCheck extensions](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-JPF).

Please click on the individual components to learn more about them.

## IoTCheck Flow
The above figure also illustrates the flow of IoTCheck that is briefly discussed in **Section 7 - Architecture** of our paper.

* IoTCheck takes a pair of apps and uses [`IoTCheck Configuration Tool`](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Infrastructure#IoTCheck-Configuration-and-Preprocessing) to provision the apps with configuration information. Currently, all of the necessary configuration information is generated automatically. For example, IoTCheck selects temperature values from a range of potential temperatures for temperature sensors (e.g., a hot reading and a cold reading): this is practical given the nature of many smart home apps. Another example, IoTCheck automatically controls the flag that controls the global-variable (i.e., `location.mode`) value generation. This flag allows IoTCheck to set every occurrence of the `location.mode` variable to a different value (by choosing it to be either `home`, `away`, or `night`). This setting facilitates conflict detection for the **global-variable interaction** category, but it is not needed for the **device interaction** category. Although there could be some app that may require human help to set up non-standard options, we did not encounter such app in our corpus.

* The [`IoTCheck Preprocessor`](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Infrastructure#IoTCheck-Configuration-and-Preprocessing) then sticks together the two apps with the [IoTCheck infrastructure](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Infrastructure). It produces instrumented Groovy code in a Groovy file that contains the two apps: it provides the apps with the necessary device drivers, methods, and API calls for the two apps to work properly.

* IoTCheck then calls the [Groovy compiler `groovyc`](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Groovy) to compile the Groovy file into bytecode.

* Finally, IoTCheck calls [JPF that has been modified for Groovy and contains IoTCheck extensions](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-JPF) to perform model checking on the bytecode. JPF uses the [`IoTCheck Simulation Framework`](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-Infrastructure#IoTCheck-Simulation-Framework) and [`IoTCheck Monitor`](https://github.com/iotuser22/iotcheck/wiki/IoTCheck-JPF#IoTCheck-Monitor) to run and model-check the bytecode on its internal VM.