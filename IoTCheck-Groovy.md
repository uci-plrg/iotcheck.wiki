# IoTCheck Groovy

When we developed IoTCheck, we used Groovy 2.5.7 and 2.5.8. The SmartThings apps written in the Groovy specification that matches the standards for Groovy 2.5.7/2.5.8.

## Groovy Compiler
For the current version of IoTCheck, we use Groovy 2.5.8 for IoTCheck groovy compiler (`groovyc`). IoTCheck calls `groovyc` to compile the instrumented Groovy code, containing a pair of Groovy apps together with the infrastructure code, to produce the bytecode file for JPF to model-check.
The Groovy compiler `groovyc` will be configured automatically with version 2.5.8 that we provide in `apache-groovy-sdk-2.5.8.zip` [here](https://github.com/iotuser22/iotcheck-vagrant/tree/master/data). This version is installed automatically if we follow the instructions for [IoTCheck setup with Vagrant](https://github.com/iotuser22/iotcheck-vagrant).

## Groovy Libraries
IoTCheck also uses 3 Groovy libraries from Groovy 2.5.7, namely `groovy-2.5.7.jar`, `groovy-dateutil-2.5.7.jar`, and `groovy-json-2.5.7.jar`. We provide these libraries [here](https://github.com/iotuser22/iotcheck/tree/master/jpf-core/lib). Running the script `iotcheck/jpf-core/lib/extract.sh` will properly extract the 3 JAR files into their respective directories. When IoTCheck is running JPF to model-check an app pair, JPF will use these libraries. For some reason, JPF's VM, in the version that we adapted for IoTCheck, did not support using the JAR files directly in JAR format.
All these will also be configured automatically if we [use Vagrant to set up IoTCheck](https://github.com/iotuser22/iotcheck-vagrant).