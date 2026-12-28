# DMA Hardware Problems

DMA-based setups add another piece of hardware that must be detected correctly by Windows. Use this page if DMA is not detected or keeps disconnecting.

## DMA not detected

Possible causes:

- Incorrect cable connections.
- Missing drivers.
- USB communication problems.
- Hardware incompatibility.
- Firmware issues.

Recommended checks:

1. **Shut down the relevant equipment** before changing physical connections.
2. Verify the connections according to the DMA instructions.
3. Check Device Manager.
4. Look for unknown devices or warning icons.
5. Verify the required drivers.
6. Test with a known-good data cable and USB port.

## DMA disconnecting randomly

Possible causes:

- Unstable USB connection.
- Faulty cable.
- Insufficient power.
- USB controller issues.
- Hardware or firmware instability.

Recommended checks:

1. Inspect all physical connections.
2. Avoid unnecessary USB extensions.
3. Try another motherboard USB port.
4. Test another known-good cable.
5. Check Device Manager for connection errors.
6. Note when the disconnection occurs — note the exact time so we can compare with logs.

## Unknown USB Device

If Windows shows an **Unknown USB Device**:

1. Open Device Manager.
2. Expand **Universal Serial Bus controllers**.
3. Locate the device showing a warning.
4. Open **Properties**.
5. Check **Device Status**.
6. Record the error code.
7. Send a screenshot to support.

{% hint style="info" %}
Not every Unknown USB Device is a DMA issue. It may be an unrelated USB device on your system.
{% endhint %}
