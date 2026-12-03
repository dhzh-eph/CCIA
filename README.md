# CCIA
Based on my CMOS Analog ICs course (ELE727)

The purpose of this project is to demonstrate the significance and detail that goes into the development of a CMOS Capacitively-Coupled Instrumentation Amplifier (CCIA). As instrumentation amplifiers (IAs) are commonly used in sensor readout circuits due to their high input impedance, high common-mode rejection ratio (CMRR), and adjustable gain, they are a core aspect of analog electronic designs.

As conventional IAs often use 3 op-amps, many considerations are required during the design process due to op-amps having high power consumption, large surface area and strict resistor matching. As such, using a single op-amp CCIA architecture is more ideal, and can achieve the same objective of obtaining high input impedance, high CMRR and adjustable gain. In this project, passive components and transistor dimensions are first obtained from theoretical calculations, verified using an ideal macromodel, and finally evaluated at the transistor level in Cadence Virtuoso to assess DC operating points, bandwidth, slew rate, output swing, linearity and noise performance.

General CCIA schematic
<img width="2194" height="1144" alt="image" src="https://github.com/user-attachments/assets/4ce4e126-13e1-47b2-aa56-07139f403705" /> </br>

First, designing for the passive component parameters is obtained as such
<img width="1254" height="922" alt="image" src="https://github.com/user-attachments/assets/d42629da-5d50-4faa-bb41-bed1f1e5f15a" />

Next, for the op-amp design, sizing was set as
<img width="966" height="1168" alt="image" src="https://github.com/user-attachments/assets/df203ddc-9912-429d-afbc-0b664acf7392" />



