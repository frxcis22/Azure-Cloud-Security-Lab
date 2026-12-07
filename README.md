# Azure Cloud Security Lab

A hands-on cloud security project focused on least-privilege access, Key Vault protections, and virtual machine backups. This was an academic lab in a simulated Azure environment.

## What I configured and verified

- **Departmental organization:** Placed the Accounting and Marketing vaults in their intended resource groups and verified the IT-managed vault in the IT resource group. Verified department tags on all three vaults.
- **Least-privilege administration:** Verified one lab-provided user per department with the Key Vault Contributor role scoped to that department’s vault. This role manages the vault resource; it does not by itself grant access to keys, secrets, or certificates.
- **Deletion protections:** Verified soft-delete and purge protection on all three vaults.
- **Backup protection:** Configured a Standard Azure VM backup policy to run daily at 7 p.m. Eastern, with 3 days of instant-restore snapshot retention and 45 days of daily recovery-point retention. Verified that all three VMs were assigned to the policy and passed the backup pre-check.

## Architecture at a glance

| Department | Vault administration | Backup protection |
| --- | --- | --- |
| Accounting | Listed user assigned at vault scope | VM assigned to the shared backup policy |
| Marketing | Listed user assigned at vault scope | VM assigned to the shared backup policy |
| IT | Listed user assigned at vault scope | VM assigned to the shared backup policy |

## Recovering from a lab crash

The original lab session crashed, so I rebuilt the configuration in a replacement environment. I checked vault placement, tags, deletion protections, role scope, and backup policy assignments against the new environment instead of relying on the original screenshots.

## What the evidence shows

- Vault-level role assignments confirm the direct management permissions I checked. They do not establish all inherited access or access to vault contents.
- I could verify only one lab-provided Accounting account. I left other directory accounts untouched.
- The initial backups were still pending at the last check. A successful pre-check and policy assignment do not demonstrate a successful backup or restore.

## Key takeaway

Configuration and verification are separate steps. A role assignment answers who can manage a resource. A backup policy records the intended schedule and retention. A completed backup and a tested restore are the evidence needed to demonstrate recoverability.

## References

- [Microsoft Learn: Azure RBAC for Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Microsoft Learn: Azure VM backup overview](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction)
- [Microsoft Learn: Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
