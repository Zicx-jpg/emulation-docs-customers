# Connecting MAKCU Step by Step

Use this guide to verify whether your MAKCU is properly connected and recognized by Windows. Work through the steps in order — each one assumes the previous step passed.

## Step 1 – Verify Windows detection

This is the first and most important check.

1. Connect MAKCU **USB 2** to your PC.
2. Press **Windows + X**.
3. Select **Device Manager**.
4. Find **Ports (COM & LPT)** and expand it.
5. Look for a device named **CH343**, **USB-SERIAL** or a corresponding serial device.

Example: `CH343 USB-to-Serial (COM7)`

If Windows shows the device with a COM number, Windows recognizes the USB-to-serial interface. **Write the COM number down** — support may ask for it.

{% hint style="warning" %}
A COM port appearing does not automatically mean the MAKCU is fully operational.
{% endhint %}

### If the device does not appear

- Verify that USB 2 is connected.
- Try another USB **data** cable.
- Try another motherboard USB port.
- Verify the CH343 driver is installed.
- Check Device Manager for unknown devices.

## Step 2 – Verify the CH343 driver

MAKCU uses a CH343 USB-to-serial driver. If the device is missing from Ports (COM & LPT):

1. Download the driver from the official MAKCU resources.
2. Install the driver.
3. Restart Windows if necessary.
4. Reconnect MAKCU USB 2.
5. Check Device Manager again.

Official driver and setup information: https://makcu.com/en/setup

## Step 3 – Check the COM port number

MAKCU's setup documentation recommends keeping the physical USB 2 COM port **below COM10**.

- COM3, COM5, COM7, COM9: OK
- COM10 or higher: may cause compatibility issues with some software.

To check or change the assigned number:

1. Open Device Manager.
2. Expand **Ports (COM & LPT)**.
3. Right-click the CH343 device.
4. Select **Properties**.
5. Open **Port Settings**.
6. Select **Advanced**.
7. Review the **COM Port Number**.

{% hint style="info" %}
Only change the number if there is a compatibility issue, and make sure it does not conflict with another active device.
{% endhint %}

{% hint style="warning" %}
MAKCU Toolkit Forwarding Mode may provide a separate **virtual** COM port with a different number from the physical CH343 port. Always use the port specified by the selected connection mode.
{% endhint %}

## Step 4 – Verify using MAKCU Toolkit

Official tool: https://makcu.com/toolkit/

1. Download and open MAKCU Toolkit.
2. Connect USB 1, USB 2 and USB 3 correctly.
3. Open the **Home** page.
4. Wait for the automatic connection check, or select **Test**.
5. Review the displayed connection status.
6. Open **Details** to inspect individual checks.

| Status | Meaning |

|---|---|

| GREEN – OK | The corresponding connection check passed. |

| YELLOW – Attention | A check needs attention. Review the displayed explanation. |

| RED – Failed | A connection check failed. Follow the diagnostic instructions. |

{% hint style="warning" %}
A green Toolkit check does not prove that Emulation has connected successfully. You must also verify the software connection separately.
{% endhint %}

## Step 5 – Verify the software connection

When supported by the application:

1. Open MAKCU Toolkit.
2. Select **Connect**.
3. Review the available connection mode.
4. Use the connection method supported by your application.
5. Verify the correct port or connection information.
6. Open the software's connection status.
7. Check whether the software appears in the Toolkit's connected-software list.

### Forwarding Mode

- Toolkit manages the physical MAKCU connection.
- Compatible software connects through the configured forwarding interface.
- The virtual COM port may differ from the physical COM port.

### Direct Mode

- Compatible software opens the physical MAKCU port directly.
- Only one application can use that port at a time.
- Toolkit may no longer be able to monitor the commands.

{% hint style="warning" %}
Do not mix physical and virtual COM settings.
{% endhint %}
