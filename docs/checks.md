# Checks

## Admin-group changes not alerted

Key `admin_group_changes_alerted`, severity critical, weight 18. New local admins are escalation made permanent. Fix: Alert on every privileged group membership change.

## Token manipulation not detected

Key `token_manipulation_detected`, severity critical, weight 18. Stolen tokens escalate without new logons. Fix: Detect impersonation and token-theft patterns.

## Service misconfigurations not scanned

Key `service_misconfig_scanned`, severity high, weight 14. Writable service paths hand out SYSTEM. Fix: Scan unquoted paths and writable service binaries.

## Sudo abuse not monitored

Key `sudo_abuse_monitored`, severity high, weight 12. Sudo rules are escalation policy, rarely reviewed. Fix: Monitor sudo use and review sudoers changes.

## Kernel exploit signals absent

Key `kernel_exploit_signals`, severity high, weight 12. Crashes before escalation are a tell. Fix: Correlate driver loads, crashes and new privileges.

## UAC bypass not signalled

Key `uac_bypass_signals`, severity medium, weight 10. Auto-elevate abuse is a standard loader step. Fix: Detect known UAC bypass registry and COM patterns.

## Privileged logons not baselined

Key `privileged_logon_baselined`, severity medium, weight 10. Odd-hour admin logons precede ransomware. Fix: Baseline privileged logon sources and hours.

## Coverage not purple-team validated

Key `purple_team_validated`, severity low, weight 6. Untested detections are assumptions, not coverage. Fix: Validate each detection with controlled escalation tests.
