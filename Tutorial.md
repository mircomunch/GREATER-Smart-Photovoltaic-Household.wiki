# Tutorial

[Description](https://github.com/mircomunch/GREATER-Smart-Photovoltaic-Household/wiki/Description) | [Items](https://github.com/mircomunch/GREATER-Smart-Photovoltaic-Household/wiki/Items) | [References](https://github.com/mircomunch/GREATER-Smart-Photovoltaic-Household/wiki/References)

The construction of the kit involves three main stages:

1.  **Connecting the power components**

2.  **Connecting the data-communication components**

3.  **Uploading the firmware and launching the cloud application**

<img src="https://github.com/mircomunch/GREATER-Smart-Photovoltaic-Household/blob/main/wiki/images/image29.png" width="612" />

<a name="fig1"></a>

_Fig.1 Schematic_

# Step 1: Power Connections

1.  Prepare a suitable frame to mount all devices. If building a
    portable kit, secure all components firmly.

2.  Use the back panel to organize the components and maintain a clean
    layout.

3.  Cut wires to appropriate lengths and attach the correct connectors.
    Use appropriately sized cables according to the expected current.

4.  Build the “Control Electronics” block for driving the relay when its
    coil voltage differs from the microcontroller supply (e.g., 24 V).
    This block uses an NPN transistor operated via a microcontroller
    GPIO, with an antiparallel diode added for protection. See [Figure 2](#fig2)
    for further details.

<img src="https://github.com/mircomunch/GREATER-Smart-Photovoltaic-Household/blob/main/wiki/images/image30.png" width="471" />
<a name="fig2"></a>

_Fig.2 Pull-down scheme_

1.  When GPIO = 0V → VR = VBE = 0V → BJT OFF → IC = Ion = 0A → Relay OFF
    → 14 connected to 12

2.  When GPIO = 3.3V → BJT ON → VBE = 0.75V → VR = 2.55V → IB = VR/R
    (R=2kΩ) = 1.28mA (\< max Current GPIO = 12mA) → IC = Ion = IB\*β
    (β=150) = 191mA (\> min ON current = 16mA) → Relay ON → 14 connected
    to 11

5.  Proceed with connections: from 1 to 27. See [Figure 1](#fig1)

    1.  The Current Clamp (CT) must be placed around the live wire that
        goes to the AC load

    2.  Terminals, connectors and cable lug will be used according to
        the connection type

6.  Test system functionality:

    1.  Verify that the PV panel charges the battery

    2.  Check DC load operation

    3.  Test inverter operation

    4.  Confirm that the relay switches the AC load correctly

(Optional) Install a battery-disconnect switch on the negative pole.


# Step 2: Data Transmission Connections


1.  Mount the microcontroller on a breadboard or PCB.

2.  Prepare an RJ45 cable to connect the MAX485 module to the charge
    controller’s RS485 COM port (pins 4, 5, and 8). See [Figure 3](#fig3)

<img src="https://github.com/mircomunch/GREATER-Smart-Photovoltaic-Household/blob/main/wiki/images/image31.png" width="326" />

<a name="fig3"></a>

_Fig.3 RJ45 Cable connection_

3.  Proceed with all other connections from 28 to 44. See [Figure 1](#fig1)

(Optional) Microcontroller pins may be reassigned, but changes must be
reflected in the firmware.