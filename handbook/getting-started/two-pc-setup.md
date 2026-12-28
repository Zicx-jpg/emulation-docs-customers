# Two-PC Setup Overview

A two-PC setup keeps the game and the software physically separated, which is the recommended way to run Emulation with MAKCU hardware.

| MAKCU port | Connect to | Purpose |

|---|---|---|

| USB 1 | Gaming PC | Device connection to the gaming PC |

| USB 2 | Second PC (runs Emulation + Toolkit) | Serial COM connection used by Emulation and MAKCU Toolkit |

| USB 3 | Mouse / controller | Input device connection |

{% hint style="info" %}
If you are using a single PC, USB 1 and USB 2 can connect to separate USB ports on that same PC.
{% endhint %}

## Why two PCs?

- The game and Emulation run on separate machines, which avoids resource conflicts.
- MAKCU USB 2, the Toolkit and Emulation stay together on the second PC, which is the layout the hardware is designed for.
- Performance problems on the gaming PC are easier to isolate.

Next: [Understanding Your MAKCU](../hardware/makcu-overview.md).
