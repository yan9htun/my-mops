# MOP: Enable iLO Remote Console Computer Lock (HPE ProLiant)

## Purpose

Make sure the host OS session is locked (or logged out) automatically when an iLO remote console session ends — including when the network link drops unexpectedly — so an unlocked desktop/console is never left exposed on the server.

## Why

The iLO remote console shows the server's local console. If an administrator logs in to the OS through the remote console and the session ends (window closed, browser crash, network drop) without locking the OS, the OS session stays logged in and unlocked. Anyone who later opens the remote console — or walks up to the physical console — inherits that logged-in session without entering OS credentials.

Remote Console Computer Lock closes that gap: when the remote console session ends, iLO triggers the OS lock (or logoff, depending on configuration).

## Prerequisites

- HPE ProLiant server with iLO 5 or iLO 6
- iLO administrator account (or an account with the Configure iLO Settings privilege)
- Maintenance awareness: this changes console session behavior for all remote console users of that server
- Confirm the OS behavior you want: lock vs log off (log off closes applications; lock preserves the session)

## Procedure — iLO web interface

1. Log in to the iLO web interface.
2. Go to **Remote Console & Media → Remote Console** (menu naming varies slightly by iLO version/firmware).
3. Find **Remote Console Computer Lock** and set it to enabled.
4. Choose the lock behavior if presented (lock the OS session on disconnect).
5. Click **Apply** and confirm the setting is saved.

## Procedure — CLI (SSH to iLO)

1. SSH to the iLO management address and log in with an administrator account.
2. Check the current value in the RIBCL/XML or Redfish interface for your firmware version before changing it; property names differ between iLO generations, so read the current configuration first instead of assuming a property name.
3. Set Remote Console Computer Lock to enabled.
4. Read the value back to verify it persisted.

> For fleet-wide rollout, use the HPE iLO Redfish API or HPE OneView / iLO Amplifier Pack templates so the setting is identical on every server, and record it in the server build checklist.

## Verification

1. Open the iLO remote console and log in to the host OS.
2. Close the remote console session without locking the OS.
3. Reopen the remote console.
4. Expected: the OS presents the lock screen (or logon screen if logoff was configured), not the unlocked desktop/session.
5. Repeat the test by dropping the network connection mid-session if your environment allows it; the OS must still lock.

## Rollback

1. Log in to the iLO web interface as administrator.
2. Go to **Remote Console & Media → Remote Console**.
3. Disable **Remote Console Computer Lock** and click **Apply**.
4. Verify by opening a remote console session and confirming the previous behavior.

## Common mistakes

- Enabling the lock but never testing the network-drop case — that is the case most likely to leave a session exposed.
- Configuring logoff where lock was intended, closing long-running console applications unexpectedly.
- Setting it on one server only; the setting is per-iLO, so new/replacement servers silently miss it unless it is in the build template.
- Assuming the OS screen-lock timeout covers this — a timeout leaves an unlocked window between disconnect and timeout.

## References

- HPE iLO documentation: Remote Console Computer Lock — https://support.hpe.com/hpesc/public/docDisplay?docId=a00018320en_us
