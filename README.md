# Azure Project 01: Secure Medical Records Vault

Private, encrypted and tamper-resistant storage for CareWell Hospitals (fictional client), built in the Azure portal in West US 2. Sensitive values in screenshots are blacked out.

![Architecture](architecture.png)

## What was built

- VNet `vnet-carewell` (10.10.0.0/16) with workstation, private endpoint and Bastion subnets
- Storage account `stcarewell44` (GRS): public access and account keys disabled, private endpoint and private DNS zone
- Key Vault with purge protection, key `key-records`, user-assigned identity `id-st-cmk`
- Windows Server VM with no public IP, reached through Azure Bastion
- Retention policy, soft delete, versioning and a lifecycle rule

## Design decisions

**Private endpoint, not service endpoint.** A private endpoint gives the storage account a private IP (10.10.2.4) inside the VNet, so public network access can be disabled. A service endpoint still uses the account's public endpoint. The private DNS zone resolves the normal storage name to the private IP.

**Customer-managed key.** The hospital owns key-records in its own Key Vault and controls rotation and disabling. Purge protection prevents permanent deletion during the retention period. Storage reads the key with the managed identity id-st-cmk, so no password is stored.

**GRS, not ZRS.** The lab suggests ZRS, but ZRS does not support the Archive tier. GRS does, and keeps a copy in a second region. The trade-off is that primary copies are not spread across availability zones.

**Access.** Account key access is disabled. The administrator has Storage Blob Data Contributor; the VM identity, standing in for the doctors' application, has Storage Blob Data Reader.

**Data protection.** Soft delete (14 days), versioning, and an unlocked 1-day retention policy on final-reports for the lab. A real hospital would retain for years.

## Problems and fixes

- **ZRS and Archive are incompatible:** used GRS.
- **New subnets are private by default:** allowed outbound access on the workstation subnet so the VM could reach the portal.
- **Portal layout differed from the lab sheet:** the secure transfer, TLS and key access settings were on the Security tab.
- **Lifecycle tier:** The rule deployed during the lab used tierToCold at 30 days instead of the required Cool tier. The screenshot shows the rule as it was deployed. tier-old-records.json is the corrected version (tierToCool); it was not re-tested because the resource group had already been deleted.

## Evidence

### Resources in rg-carewell-records (1 of 2)

![Resources in rg-carewell-records (1 of 2)](screenshots/01-resources-a.png)

### Resources (2 of 2)

![Resources (2 of 2)](screenshots/02-resources-b.png)

### 1. Laptop blocked from lab-reports (403)

![1. Laptop blocked from lab-reports (403)](screenshots/03-laptop-blocked-lab-reports.png)

### 1. Laptop blocked from final-reports (403)

![1. Laptop blocked from final-reports (403)](screenshots/04-laptop-blocked-final-reports.png)

### 2. Storage name resolves to 10.10.2.4

![2. Storage name resolves to 10.10.2.4](screenshots/05-nslookup-private-ip.png)

### 2. Upload from the VM through Bastion

![2. Upload from the VM through Bastion](screenshots/06-upload-through-bastion.png)

### 3. Encryption with a customer-managed key

![3. Encryption with a customer-managed key](screenshots/07-encryption-customer-managed-key.png)

### 4. Time-based retention policy

![4. Time-based retention policy](screenshots/08-retention-policy.png)

### 4. Delete refused by the policy

![4. Delete refused by the policy](screenshots/09-immutable-delete-refused.png)

### 5. Soft-deleted blob

![5. Soft-deleted blob](screenshots/10-blob-deleted.png)

### 5. Blob restored

![5. Blob restored](screenshots/11-blob-restored.png)

### 5. Content before restore (version 3)

![5. Content before restore (version 3)](screenshots/12-version-3-content.png)

### 5. Making an earlier version current

![5. Making an earlier version current](screenshots/13-version-list.png)

### 5. Content after restore (version 2)

![5. Content after restore (version 2)](screenshots/14-version-2-restored.png)

### 6. Lifecycle rule enabled

![6. Lifecycle rule enabled](screenshots/15-lifecycle-rule-enabled.png)

### 6. Lifecycle rule as deployed

![6. Lifecycle rule as deployed](screenshots/16-lifecycle-json-as-deployed.png)

### 7. RBAC role assignments

![7. RBAC role assignments](screenshots/17-role-assignments.png)

### 7. Account key access disabled

![7. Account key access disabled](screenshots/18-account-key-access-disabled.png)

### 7. Reader identity can list files

![7. Reader identity can list files](screenshots/19-reader-can-list.png)

### 7. Reader identity cannot upload

![7. Reader identity cannot upload](screenshots/20-reader-upload-refused.png)

## Lifecycle rule

Corrected rule: [tier-old-records.json](tier-old-records.json)

## Clean-up

The resource group was deleted after the evidence was collected.
