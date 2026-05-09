RHEL 8/9 Patching with Active Directory DNS Auto-Fix
This project automates RHEL patching while solving the "Could not resolve hostname" error. It connects to hosts directly via IP and proactively repairs missing or broken Active Directory (AD) DNS records.
🌟 Key Features
IP-Based Connection: Uses ansible_host to bypass DNS failures during the SSH handshake.
Proactive DNS Repair: Checks AD for "A" records and creates them if missing.
Conflict Protection: Detects if an existing DNS record points to a different IP than Satellite and halts the update for that host to prevent data corruption.
Multi-Domain Ready: Dynamically targets specific Domain Controllers and Zones per host.
Safe Repo Staging: Isolates redhat.repo to ensure patching only uses official Red Hat channels.

Prerequisites
1. Satellite 6.17 Configuration
Add these Parameters to your Host Groups or individual Hosts in Satellite:
dns_zone: The AD DNS Zone (e.g., ://internal.com).
dns_dc: The FQDN of the Domain Controller managing that zone.

2. AAP 2.5 Inventory Source
Configure your Satellite Inventory Source Variables as follows:

want_params: true
compose:
  ansible_host: foreman_ipv4
  dns_zone: dns_zone
  dns_dc: dns_dc

3. AAP Credentials
Machine Credential (Windows DC):
Become Method: runas
Become Username: Administrator (or a service account with DNS rights).
📂 Project Structure
updateSystems_dns_recovery.yml: The main orchestration playbook.
roles/update_systems/: The patching role for RHEL 8/9.

🔍 Logic Flow
1. Direct Connect: Ansible hits the host via the IP stored in ansible_host.
2. DNS Check: A PowerShell script on the dns_dc checks for the record.
    - Trim Logic: Uses .Trim() to prevent null-valued expression errors and hidden whitespace mismatches.
3. Validation:
    - If Missing: Creates the "A" record.
    - If Conflict: Logs a failure and skips the host.
4. Patching: If DNS is healthy, the update_systems role runs.
5. Reporting: Generates a summary of all successes, failures, and conflicts.

⚠️ Known Issues & SSL
The playbook currently uses ansible_winrm_server_cert_validation: 
ignore to handle internal Windows CA certificates. For production environments, it is recommended to inject your Root CA into the AAP Execution Environment.

