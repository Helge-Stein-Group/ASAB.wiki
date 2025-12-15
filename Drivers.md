## Relevance in the architecture
The drivers serve as a middle layer between the interface of the respective device and the Python scripts using it.
This wrapping makes the various functions of a device available _via_ a Python interface, even though the device itself may not provide an API for Python.

When implementing a driver for a new instrument, several aspects need to be considered in the design phase.
These are elucidated in the following section.

## Considerations when designing new drivers
### Check for reuse
Prior to implementing a new driver it should be checked whether the device can reuse an existing one.
This is especially the case if the device that shall be connected provides the same or very similar functions to a device that already has a driver.

### Check for consistency
Tightly connected to the aspect of reusability is the consideration of consistency.
If a new driver needs to be implemented for a device with the same functionality to one that is already connected to the ASAB system, it must be ensured that the two drivers provide the same functions under the same names.
This is crucial, because it ensures that the two devices and the two drivers can be used interchangeably with the same actions.
In this case, the implementation of an additional action for the new driver is obsolete.

### Independence of other drivers
Drivers should not deploy other drivers to preserve the modularity of the system.
Only if the drivers are independent of each other, they can be exchanged, replaced or removed.
Imports from other drivers should therefore be avoided.

### Low level functionality
The drivers are supposed to provide low level functionality.
In the ASAB setup, this does not necessarily mean that it must provide the options to control e.g. individual mortors, but rather small and well-defined pieces of functionality that are reasonably only used together.
More complex functions that combine several lower level functions are to be implemented as an action.
This approach ensures flexibility towards various combinations of driver functions in actions.

## Available drivers as of October 2025

### Arduino_driver
This driver provides four classes.

#### `emulatedPort`
This class is used for testing and development purposes.
It is designed to emulate the interface of an Arduino Uno with all the functions that are relevant in the context of the ASAB setup.
If an Arduino-Object is initialized, the serial port is initialized as an instance of the `emulatedPort` class if the parameter `simulated` is set to `True`.
IN this case, software functions can be tested without requiring a connection to the hardware.

#### `Arduino`
This class wraps the functions of an Arduino Uno.
When using this class, an Arduino Uno board needs to be connected to the computer executing the code unless the `simulated` parameter is set to `True`.

#### `ArduinoRelay`
In this class, the functionalities of an Arduino Relay Shield are wrapped.
Since the shield can only be used together with an Arduino board, the initialization requires an instance of the `Arduino` class to be passed.
Since this class uses the port obtained from the `Arduino` object, it does not need an option to emulate its functions on its own.

#### `ArduinoValve`
This class is one that relies heavily on the CetoniDevice_driver.py.
This is not ideal yet necessary since this class makes sure that the selenoid valve, which is currently part of the setup, offers the same functions as the other valves included in the Cetoni part of the setup.
The selenoid valve can therefore be treated as any other valve in the setup when e.g. iterating over lists of valves.
In this case, the consistency aspect was ranked higher than the independence of the drivers.

### CetoniDevice_driver
This driver defines three classes and two global functions.
It serves to control the Cetoni part of the ASAB setup, which is used as the core component, to which all other devices are physically connected.

#### `valveObj` (class)
This class inherits the functions of a valve as defined in the QmixSDK.
The purpose of creating a class within the ASAB package for this is to maintain flexibility for adding further functions to the class without alterations in the SKD provided by the CETONI GmbH.
It is therefore possible to deploy the QmixSDK out of the box using this ASAB class.

#### `pumpObj` (class)
This class wraps the Pump class as defined in the QmixSDK.
The reason for the decision to create an ASAB internal class for this is the same as described for the `valveObj` class.

#### `cetoni` (class)
In this class, the basic functions of the Cetoni part of the setup are wrapped.
It provides functions that operate globally on the setup.
The most central function of this class that needs to be run every time the setup is started is `prepareCetoni`.
This function collects all the connected valves, pumps and I/O channels.
The latter are currently not used.

#### `loadValvePositionDict` (function)
Since the QmixSDK represents the position of valves as integers and each valve has a name, it was considered more human-friendly to define the valve positions with the combination of the valve name and the valve position in a string according to the format `<valve name>.<position>`.
The `position` ranges from 0 to the number of positions available for the respective valve.
For the translation between the naming of the valve positions according to the QmixSDK and the one according to the ASAB package, a dictionary needs to be created by the user in a .txt file.
This function allows the user to load this file in a dictionary object in the current session, which will be used during all the session.

#### `getValvePositionDict` (function)
This function allows to get the ValvePositionDict either from a dictionary object adhering to the correct format or from a path specified as a string.
This function facilitates the usage of some functions, because the ValvePositionDict is a central part when executing an experiment on the ASAB setup.
Due to its key importance, the ValvePositionDict is passed to many functions.
For some of them it is more convenient to pass the ValvePositionDict as a dictionary object, while in other cases it must be loaded from a file.
To alleviate the burden on the user to differentiate between these cases, the `getValvePositionDict` is provided to create functions that accept either type as an input.

### Palmsens_driver
This driver defines one class and two global functions.
With this driver, a PalmSens4 device can be used to perform electrochemical experiments.

#### `PalmsensDevice` (class)
This class wraps some of the functions provided by the PalmSens SDK.
This wrapping is done to maintain the possibility to extend the capabilities of the class while using the unchanged SDK as provided by the manufacturer of the device.
It is important to note that the version of the PalmSens SDK that is currently used with the ASAB setup at the HIU is not compatible with Python versions > 3.8.
Therefore, the clr package has to be used to load a .dll file, which will not be found otherwise. (Credits go to Aleksei Sanin for finding this neat solution.)
According to PalmSens, the newer version of the SDK should support Python versions > 3.8 out of the box.
This newer version was however not yet tested with the ASAB software.

#### `get_electrochemistry_method` (function)
This function is used to extract the method to be run on the PalmSens4 to execute the experiment.
In the `method_instance` used as one of the inputs, is a method defined in the PalmSens SDK.
This function parameterizes the method needed for the experiment.

#### `retrieveData` (function)
This is a global function defined to retrieve the data of the measurement.
It returns the loaded data as a dictionary for further processing.

### balance_driver
This driver defines two classes.

#### `balance` (class)
This class defines a Python interface to read out the serial messages of a Sartorius Entris II balance.
Analog to the Arduino class, it offers a parameter `simulated` to specify whether the actual hardware or an emulation of the interface shall be used.

#### `emulatedPort` (class)
Analog to the Arduino driver, this class provides an emulation of the balance interface to enable tests without the hardware being connected.

### densiVisco_driver
This driver defines three functions.

#### `measure` (function)
This function is used to trigger a measurement on the densimeter and viscometer.
This means that a .lims file is created in the input directory of the densimeter and viscometer.
This directory is continuously monitored by the device and the .lims file is therefore automatically processed as soon as it is saved in this directory and the device is available.

#### `check` (function)
This function serves a purpose very similar to the one covered by the `measure` function.
However, instead of a measurement, this function triggers a check by creating a .lims file.

#### `retrieveData` (function)
This function serves to load the output files from the output directory of the device.
It prepares a dictionary based on the data, replacing invalid data by `NaN`.

### uvVis_driver
This driver is supposed to support the UV-vis module in the Cetoni part of the setup.
As of October 2025, this driver is not yet implemented and the UV-vis module was not yet deployed using the ASAB package.