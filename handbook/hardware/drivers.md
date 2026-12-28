# Drivers & Windows Security

## CH343 driver

MAKCU uses a CH343 USB-to-serial driver. Install it from the official MAKCU resources: https://makcu.com/en/setup

1. Download the driver from the official MAKCU resources.
2. Install the driver.
3. Restart Windows if necessary.
4. Reconnect MAKCU USB 2.
5. Confirm the CH343 device appears under Ports (COM & LPT).

## Windows Security and Defender

Security software can quarantine files or block the launcher. If software does not open or files go missing:

1. Open **Windows Security → Virus & threat protection**.
2. Check **Protection history** for quarantined files and restore them.
3. Add an exclusion for the Emulation installation folder.
4. Restart the launcher and verify the files.

{% hint style="info" %}
On the second PC, staff may recommend disabling Windows Security and Windows Defender using Sordum tools. Follow staff instructions and only use official sources.
{% endhint %}

## USB rules that save time

- Use a proper **data** USB cable, not a charge-only cable.
- Prefer motherboard USB ports over hubs or extensions.
- Shut down the equipment before changing physical connections.
