# Active Directory Security & Access Control Audit

**Curette Gonzalez** | Independent cybersecurity portfolio project | December 20, 2026

## Project summary

I performed a scoped Active Directory security audit in the Server Academy browser-based Windows Server simulation. I collected configuration evidence using PowerShell, reviewed privileged group membership and user account status, identified two domain password and lockout policy weaknesses, and remediated both using the Group Policy Management Editor. I then re-queried the domain policy to confirm that the new values were returned.

The project demonstrates security auditing, identity and access governance, Group Policy administration, structured troubleshooting, and post-change verification. It uses a simulated training domain, not a production system or an employer environment.

## Environment and scope

- Provider: [Server Academy Windows desktop sandbox](https://www.serveracademy.com/desktop).
- Simulated domain and forest: `ad.serveracademy.com`.
- Reported domain functional level: `Windows2016Domain` (this is not an operating system version).
- Tools: Active Directory Users and Computers, Windows PowerShell, Group Policy Management Editor.
- Scope: default domain password and account lockout policy, direct membership of Domain Admins, and visible user account attributes returned by the simulator.

## Audit findings and outcomes

| ID | Observation before changes | Remediation / disposition | Result |
| --- | --- | --- | --- |
| AD-001 | Minimum password length: 7 characters | Increased to 14 in Default Domain Policy | Configuration verified |
| AD-002 | Lockout threshold: 0, so failed sign-ins do not trigger lockout under this policy | Set threshold to 10; explicitly configured duration and reset interval to 30 minutes | Configuration verified |
| AD-003 | Administrator enabled; PasswordNeverExpires = True | Review account purpose, credential management and approved exceptions; no built-in account modified | Open for review |

The password and lockout targets were chosen for this exercise; they are not a claim of NIST, CIS or other framework compliance. Production changes require policy approval, compatibility review, compensating controls, change management and testing.

### Baseline and final policy

| Policy property | Before (PowerShell) | After (PowerShell) |
| --- | ---: | ---: |
| Minimum password length | 7 | 14 |
| Account lockout threshold | 0 | 10 |
| Lockout duration | 30 minutes | 30 minutes |
| Lockout observation window | 30 minutes | 30 minutes |
| Complexity enabled | True | True |
| Password history | 24 | 24 |
| Maximum password age | 42 days | 42 days |
| Minimum password age | 1 day | 1 day |
| Reversible encryption enabled | False | False |

The initial Group Policy Editor displayed lockout duration and reset interval as Not Defined even though the PowerShell baseline returned 30 minutes. The final editor explicitly displayed 30 minutes for both. During the threshold change the editor suggested 10-minute intervals and enabled Administrator lockout; I corrected the intervals to 30 minutes and restored Allow Administrator account lockout to Not Defined.

### Privileged access review

`Get-ADGroupMember -Identity "Domain Admins"` returned exactly one direct member: Administrator. No unexpected direct members were observed in that result. Nested groups, other privileged groups, delegated rights and effective permissions were outside the tested scope.

### Account inventory

| Account | Enabled | PasswordNeverExpires | Observation |
| --- | --- | --- | --- |
| Administrator | True | True | Active privileged account; password exception warrants review |
| Guest | False | True | Disabled |
| krbtgt | False | False | Built-in Kerberos account; leave unchanged |

The limited inventory did not establish an inactive-account population, password rotation history or effective access to resources.

## Remediation method and troubleshooting

An attempt to use `Set-ADDefaultDomainPasswordPolicy` returned `CommandNotFoundException` in the simulator. I used the graphical alternative, edited Default Domain Policy, navigated to Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies, and applied the selected settings. I verified the final configuration with the same read-only PowerShell query used at baseline. See [commands and verification notes](COMMANDS.md).

## Evidence

| Screenshot | What it demonstrates |
| --- | --- |
| [01 — Domain discovery](evidence/01-domain-discovery.webp) | Reported domain and forest |
| [02 — Password baseline](evidence/02-password-policy-before.webp) | 7-character minimum; lockout threshold zero |
| [03 — Domain Admins](evidence/03-domain-admin-membership.webp) | One direct member returned |
| [04 — Account review](evidence/04-user-account-review.webp) | Three account records and expiration settings |
| [05 — Failed write command](evidence/05-powershell-remediation-unavailable.webp) | Simulator's unsupported remediation cmdlet |
| [06 — GPO password baseline](evidence/06-gpo-password-policy-before.webp) | Original graphical password policy |
| [07 — GPO password target](evidence/07-gpo-password-length-target.webp) | 14-character length entered in editor |
| [08 — GPO lockout result](evidence/08-gpo-lockout-policy-after.webp) | Final 10/30/30 values; Administrator setting restored |
| [09 — Post-remediation validation](evidence/09-powershell-post-remediation-validation.webp) | Final PowerShell values of 14 and 10, and both 30-minute intervals |

![Baseline password and account lockout policy](evidence/02-password-policy-before.webp)

![Final Group Policy lockout configuration](evidence/08-gpo-lockout-policy-after.webp)

![PowerShell re-query confirming the configured values](evidence/09-powershell-post-remediation-validation.webp)

## Results and limitations

- Two configuration findings remediated and re-queried successfully in the simulation; one account-management review remains open.
- No actual login attempt or password change was used to test enforcement. No production Active Directory, domain-joined endpoint, replication, GPO application across clients, or live RBAC authorization was tested.
- The simulation supports some but not all Active Directory PowerShell cmdlets. The failed write attempt is recorded, not represented as a successful command.
- No former employer environment or real customer identities were used.

## References

- [Microsoft Learn — Get-ADDefaultDomainPasswordPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addefaultdomainpasswordpolicy)
- [Microsoft Learn — Set-ADDefaultDomainPasswordPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-addefaultdomainpasswordpolicy)
- [Microsoft Learn — Get-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adgroupmember)
- [Microsoft Learn — Account lockout threshold](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-threshold)
- [Microsoft Learn — Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
