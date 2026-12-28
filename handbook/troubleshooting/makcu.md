# MAKCU Problems

Before working through these problems, confirm the basics in [Connecting MAKCU Step by Step](../hardware/makcu-connection-guide.md).

## MAKCU not found

Check:

- USB 2 connection.
- CH343 driver.
- Device Manager.
- USB cable.
- Correct PC (USB 2 belongs on the PC running Emulation).

## COM port already in use

Another program may already be using the physical or virtual COM port.

Solution:

1. Close other MAKCU applications.
2. Close unnecessary browser tabs using the MAKCU connection.
3. Check whether MAKCU Toolkit is still running in the system tray.
4. Use the correct port for the selected mode.

{% hint style="info" %}
Only one application can directly hold the same physical COM port.
{% endhint %}

## MAKCU connected but mouse does not work

Check:

1. USB 1 goes to the **gaming PC**.
2. USB 3 has the **mouse** connected.
3. USB 2 is connected to the correct PC.
4. Try another supported mouse.
5. Check for USB errors.
6. Verify the device firmware through the official Toolkit.

## Mouse disconnects randomly

Possible causes:

- Poor cable connection.
- Power limitations.
- Unsupported peripheral.
- Polling-rate incompatibility.

MAKCU documentation specifies a maximum effective polling rate of **1000 Hz**. Test at 1000 Hz rather than 2000, 4000 or 8000 Hz.

## Green LED but software does not connect

A green LED only indicates a hardware-side connection state. Check:

- Whether Windows detects the COM device.
- Whether the Toolkit detects MAKCU.
- Whether the correct physical or virtual COM port is selected.
- Whether another application is using the port.
- Whether your software supports the selected MAKCU connection protocol.
