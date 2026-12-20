# Commands and verification notes

These individual commands were executed in a simulated training domain. Run only in an authorized lab or approved administrative context.

## 1. Read-only domain discovery
```powershell
Get-ADDomain
```

## 2. Read-only password/lockout baseline
```powershell
Get-ADDefaultDomainPasswordPolicy
```

## 3. Read-only direct Domain Admins review
```powershell
Get-ADGroupMember -Identity "Domain Admins"
```

## 4. Read-only account inventory
```powershell
Get-ADUser -Filter * -Properties Enabled,PasswordNeverExpires,LastLogonDate | Select-Object Name,Enabled,PasswordNeverExpires,LastLogonDate
```

## 5. Attempted write — unsuccessful in the simulator

The following real Active Directory cmdlet was entered but unavailable. It changes domain policy in a supported environment; it is shown for troubleshooting evidence only and is not required to reproduce the read-only audit.

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "ad.serveracademy.com" -MinPasswordLength 14 -LockoutThreshold 10
```

Observed error: CommandNotFoundException. No successful change was attributed to this command.

## 6. Graphical alternative

In Group Policy Management Editor, edit Default Domain Policy:

Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies

- Password Policy: Minimum password length = 14.
- Account Lockout Policy: threshold = 10, duration = 30 minutes, reset counter after = 30 minutes, Allow Administrator account lockout = Not Defined (original state restored).

Leave the remaining settings unchanged.

## 7. Read-only re-query
```powershell
Get-ADDefaultDomainPasswordPolicy
```

Expected values were confirmed by the returned simulation output:
```text
MinPasswordLength        : 14
LockoutThreshold         : 10
LockoutDuration          : 00:30:00
LockoutObservationWindow : 00:30:00
```

This validates displayed configuration values only, not authentication enforcement or GPO propagation to a separate client.
