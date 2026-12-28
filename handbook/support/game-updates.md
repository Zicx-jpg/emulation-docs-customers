# Game Updates & Compatibility

Game updates can temporarily break compatibility. Emulation is tested against every new game patch before it is declared ready — always wait for the **green light** before launching after a game update.

## How we communicate an update

When a new game patch is released, you will see an announcement like this in the official channel:

> **Checking the Latest Game Patch**
>
> A new game update has just been released. Our team is currently checking the latest game patch to ensure Emulation remains compatible and works as intended. Please wait while we verify the new version. It may still work, but we strongly recommend waiting until the green light before launching.
>
> **Status**
> - 🟢 Operational → 🟠 Updating
> - Started: just now

Once verification is complete, a follow-up announcement confirms everything is ready:

> **Latest Game Patch Verified**
>
> A new game update has been released. We have successfully checked and tested the latest game patch. Emulation has now been updated and is ready to use with the latest game version. You can safely launch and get back in-game.
>
> **Status**
> - 🟠 Updating → 🟢 Operational
> - Latest patch: verified & updated
> - Compensation: affected users will receive compensation for the downtime

## Status labels

| Label | Meaning |

|---|---|

| Operational | Confirmed working. |

| Monitoring | Update deployed, monitoring for issues. |

| Investigating | Problem confirmed and being investigated. |

| Maintenance | Service temporarily unavailable. |

| Fixed | Solution deployed and verified. |

| Resolved | Issue no longer reproducible. |

{% hint style="warning" %}
Launching during an **Updating** or **Maintenance** state can lead to missing ESP, missing skeleton or incorrect game data. Wait for **Operational**.
{% endhint %}
