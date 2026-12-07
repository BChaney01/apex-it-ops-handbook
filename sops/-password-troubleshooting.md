# VPN & Password Reset Troubleshooting Guide

## 1. Self-Service Password Reset (SSPR)
* Navigate to the internal identity portal (`https://apexlogistics-demo.com`).
* Enter your corporate email address and complete the Multi-Factor Authentication (MFA) prompt.
* Create a new password with at least 12 characters, including uppercase, lowercase, and numbers.
* Wait 5 minutes for directory sync before signing into M365 or workstation devices.
  
## 2. VPN Connection Errors
* Confirm local Wi-Fi or Ethernet connectivity is active by loading an external webpage.
* Restart the Apex SecureConnect VPN client completely from the system tray.
* Approve the MFA push notification on your registered mobile device within 30 seconds.
* If Error 619 or 809 persists, switch to the secondary gateway (`https://apexlogistics-demo.com`).
  
## 3. Escalation Matrix 

| Issue Severity | Example Scenario | Target Response | Escalation Tier |
| : --- | :--- | :--- | :--- |
| Low | Standard password reset | 2 Hours | Tier 1 Help Desk |
| Medium | Single-user VPN timeout | 1 Hour | Tier 2 Network Ops |
| High | Regional gateway outage | 15 Minutes | Tier 3 Infrastructure |
