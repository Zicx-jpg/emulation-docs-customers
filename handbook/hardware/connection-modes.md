# Connection Modes Explained

MAKCU can be used in two connection modes. Use the mode that your version of Emulation officially supports — never assume both work the same way.

|  | Forwarding Mode | Direct Mode |

|---|---|---|

| Who manages the device | MAKCU Toolkit | Your software directly |

| Port used | Virtual COM port from Toolkit | Physical MAKCU COM port |

| Toolkit monitoring | Toolkit monitors commands | Toolkit may not see commands |

| Multiple apps | Supported through forwarding | Only one application at a time |

## How to choose

- Use the mode listed as supported for your Emulation version.
- Note the exact port name/number shown for that mode and use it in the software.
- If the software does not appear in Toolkit's connected-software list in Forwarding Mode, re-check the port settings.

{% hint style="warning" %}
Never mix physical and virtual COM settings. If you switch modes, update the port in the software too.
{% endhint %}

If you are unsure which mode applies to you, ask support — see [Contacting Support](../support/submitting-a-ticket.md).
