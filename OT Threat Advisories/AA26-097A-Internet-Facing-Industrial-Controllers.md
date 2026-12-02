# OT Threat Advisory and Plan of Action

## Reported targeting of internet-facing industrial controllers

For critical infrastructure asset owners, operations leaders, controls engineers, and security teams.

## Threat assessment

U.S. government agencies reported that actors they assess to be affiliated with a foreign government gained access to internet-facing programmable logic controllers (PLCs) at U.S. critical infrastructure organizations. The updated advisory describes activity involving controllers from multiple manufacturers. The attribution applies to the reported campaign. Assess any local activity on site-specific evidence. [Joint advisory AA26-097A, April 7, 2026, updated July 22, 2026](https://www.pa.gov/content/dam/copapwp-pagov/en/homelandsecurity/documents/cyber/iranian_cyber_actors_july2026.pdf). The reported access behavior maps to [MITRE ATT&CK for ICS T0883 — Internet Accessible Device](https://attack.mitre.org/techniques/T0883/).

Immediate decision for asset owners. Determine whether industrial controllers are directly reachable from the internet, which essential processes they support, and whether available records show engineering activity outside approved work. Direct exposure calls for expedited remediation. Unexpected controller changes or unauthorized access warrant incident triage. If the process is unsafe or a critical service degrades, activate site emergency or continuity procedures while the investigation proceeds.

## Plan of action by finding

| Finding | Action and owner | Evidence to record |
| --- | --- | --- |
| External reachability is unknown | OT network administration reviews inventories, diagrams, firewall records, and approved remote access paths. Controls engineering identifies dependent processes. | Controllers reviewed, determination, evidence used, and unresolved visibility gaps. |
| Direct internet exposure is confirmed | OT network administration proposes the narrowest change that removes exposure. The shift supervisor and controls engineer identify dependencies and agree on safe change conditions and verification. | Affected asset, dependencies, approver, implementer, post-change reachability, and operator verification. |
| Engineering access or changes fall outside approved work | The incident lead opens triage and preserves evidence. Controls engineering compares logic, parameters, and modes with baselines and work orders. Operations verifies the process state. | Logs and timestamps, baseline differences, field observations, assessment, and confidence. |
| Supervisory data are degraded or conflict | The duty operator verifies local conditions. The shift supervisor directs continuity actions if the operating state remains uncertain. Security and controls engineering review access and change records. | Last reliable reading, field observations, process or service impact, and uncertainties. |
| Safety limit is breached or critical service degrades | The shift supervisor invokes emergency or continuity procedures. The incident lead coordinates investigation in parallel. Plant leadership activates designated notification channels as needed. | Emergency actions, operating restrictions, notifications, service impact, and recovery criteria. |

## Actions by position and controls access

Assign these actions using site permissions, shift procedures, and delegated authorities. Where one person fills several roles, record who authorized the action and who verified the result.

| Position and access level | Actions within authority | Handoff |
| --- | --- | --- |
| Monitoring or dispatch<br>Read-only HMI, alarms, and historian | Record affected points, onset time, conflicting indications, and last reliable readings. Check scheduled maintenance. | Send observations to the duty operator and shift supervisor. |
| Duty operator<br>Authorized HMI and local controls | Verify equipment state, critical readings, and service delivery using approved local indications. Follow established procedures to maintain safe service. | Report unexplained behavior, degradation, or an uncertain process state to the shift supervisor. |
| Shift supervisor<br>Operating and emergency authority | Establish the safe operating posture, assign field verification, and identify functions required during containment or recovery. | Give technical teams operating constraints and name the operator who will verify the process afterward. |
| I&C technician<br>Field devices and approved maintenance | Check suspect readings against independent measurements. Review calibration and work history. Capture discrepancies before adjustments when conditions permit. | Send unexplained differences to controls engineering and flag immediate process implications to operations. |
| Controls engineer<br>Privileged controller and supervisory configuration | Preserve change records. Compare logic, parameters, and modes with approved baselines. Prepare a restoration plan and verify controller and process behavior with operations. | Refer unexplained changes to the incident lead and obtain site authorization before restoration. |
| OT network or identity administrator<br>Firewall, segmentation, accounts, and remote access | Verify external reachability using existing records. Preserve access logs. Implement authorized restrictions and verify required communications. | Report the change, evidence, and service impact to operations, controls engineering, and the incident lead. |
| Security operations or incident lead<br>Telemetry and incident coordination | Correlate access, network, engineering, and controller records. Compare evidence with the advisory and document findings, confidence, and open questions. | Brief plant leadership and coordinate external reporting through the designated contact. |
| Vendor or integrator<br>Temporary, scoped engineering access | Confirm authorized assets, account, work order, and session window. Provide session and change records. End access after the work. | Pause for authorization if scope needs to expand. Report unexpected activity to the site sponsor. |
| Plant manager or incident executive<br>Organizational and continuity authority | Assign resources and decision owners. Resolve service continuity tradeoffs within delegated authority. | Coordinate executive, customer, and regulatory communications through designated channels. |

## Verification and closure

For each planned containment or restoration action, name the approver, the person executing the change, and the operator verifying the process afterward. Record expected operating conditions and rollback criteria before the change. Close the action after verifying the access path or configuration, confirming required controls and alarms function as intended, and assigning an owner and due date to any remaining risk. Keep the evidence with the incident or change record.

Supporting guidance. [NIST SP 800-82 Rev. 3, Guide to Operational Technology Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final). [CISA, Primary Mitigations to Reduce Cyber Threats to Operational Technology](https://www.cisa.gov/sites/default/files/2025-05/fact-sheet-primary-mitigations-to-reduce-cyber-threats-to-operational-technology-508c.pdf).
