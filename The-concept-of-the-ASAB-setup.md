The ASAB setup was created as a part of a larger Materials Acceleration Platform
(MAP) that was designed to cover the process from electrode and electrolyte
preparation and characterization all the way to tests and analyses on the cell
level. All this is supposed to happen in an as automated manner as possible.
Today, the MAP runs under the name _POLiS MAP_ at the Helmholtz-Institute Ulm
(HIU).

In this context, the ASAB system covers the capability of formulating electrolyte
solutions from stock solutions and characterize them based on their
physico-chemical and electrochemical properties. The formulated electrolytes
can also be output for further use e.g. in the AutoBASS system.

## Hardware setup
In its state as of October 2025, the ASAB setup comprises the following hardware
components that can be connected to it:

- CETONI System including 6 syringe pumps, 10 eleven-port rotary valves, 
a UV-vis module, heating and cooling modules and a Base 600 module all from
CETONI GmbH
- Densimeter DMA 4100 M from Anton Paar Germany GmbH
- Viscometer Lovis 2000 M/Me from Anton Paar Germany GmbH
- Oxford Instruments X-Pulse Benchtop NMR from Oxford Instruments plc
- electrochemical measuring cell manufactured in-house for electrochemical
impedance spectroscopy (EIS) in a two electrode setup run by a PalmSens4 by
PalmSens BV
- a selenoid valve controlled by an Arduino:registered: Uno
- a Sartorius Entris II balance from Sartorius AG

Each of these hardware components comes with their specific interface and/or API.
The ASAB software package provides a single interface to combine the different
components _via_ a single interface as one flexible module.
This enables the performance of complex workflows and experiments by scripting
and calling a few high-level commands. This significantly facilitates the
incorporation of ASAB's capabilities into the MAP compared to connecting each
of the components individually.