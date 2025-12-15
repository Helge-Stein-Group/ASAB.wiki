The software is designed with modularity in mind. Therefore, each device connected
to the ASAB setup comes with a driver and associated actions. This design allows
the exchange of devices for other ones with the same functionality by providing
a driver for the new device. This will not affect the functionality of the actions
and thus the full system given the driver is designed to have the same functions
with equivalent outputs as the original one. Furthermore, the addition of new
devices can easily be done by creating a driver and action file for the respective
device.

The functionalities provided in the actions layer can be exposed to the MAP. For exposing them, there are two ways. Either the functions in the actions layer are called directly, which is only reasonable if the remaining laboratory forms the MAP. Otherwise, the use of FINALES and a tenant for the module is advised. Information concerning the creation of a tenant can be found in the documentation of the FINALES package.

The layers of this architecture are shown in the diagram below.
```mermaid
block-beta

columns 4

MAP:4

block: Actions["\n\n\n Actions"]:4

    CetoniDevice_action["CetoniDevice"]
    DensiVisco_action["DensiVisco"]
    NMR_action["NMR"]
    balance_action["balance"]:4
end

block: Drivers["\n\n\n Drivers"]:4
    CetoniDevice_driver["CetoniDevice"]
    DensiVisco_driver["DensiVisco"]
    NMR_driver["NMR"]
    balance_driver["balance"]:4
end

block: Devices["\n\n\n Devices"]:4
    Cetoni["Cetoni modules"]
    DMA["DMA 4100 \n + \n Lovis 2000 ME"]
    NMR["Oxford Instruments \n X-Pulse Benchtop NMR"]:4
    balance["Sartorius Entris II"]
end



Cetoni --> CetoniDevice_driver
CetoniDevice_driver --> CetoniDevice_action
DMA --> DensiVisco_driver
DensiVisco_driver --> DensiVisco_action
NMR --> NMR_driver
NMR_driver --> NMR_action
balance --> balance_driver
balance_driver --> balance_action

```