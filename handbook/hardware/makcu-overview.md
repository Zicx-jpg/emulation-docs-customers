# Understanding Your MAKCU

MAKCU is the hardware device that connects your PCs and your mouse. Knowing what each port and LED means makes troubleshooting much faster.

## The three USB ports

MAKCU has three USB ports with different purposes. Each one has a specific job — do not swap them.

| Port | Connect to | Purpose |

|---|---|---|

| USB 1 – Gaming PC | Gaming PC | Handles the device connection to the gaming PC |

| USB 2 – Management / COM | PC running Emulation | Creates the serial COM connection, used by Emulation and MAKCU Toolkit |

| USB 3 – Mouse / Controller | Your mouse | Input device connection |

Normal connection layout: **USB 1 → Gaming PC**, **USB 2 → PC running Emulation**, **USB 3 → Mouse or controller**.

## LED indicators

- **Solid ON** — the corresponding side detects a connected device.
- **Solid OFF** — no device is detected on that side.
- **Slow blinking** — the device may be in a warning, adjustment or temporary configuration state.

## If the LEDs are not behaving normally

1. Wait approximately 10 seconds.
2. Check all connections.
3. Disconnect all cables for 10 seconds.
4. Reconnect in the normal operating layout.
5. Check Device Manager.
6. Run the official Toolkit diagnostics.

{% hint style="warning" %}
LEDs alone cannot confirm that the software is communicating correctly. Always verify the software connection separately.
{% endhint %}

Next: [Connecting MAKCU Step by Step](makcu-connection-guide.md).
