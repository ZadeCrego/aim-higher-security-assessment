# Aim Higher College security assessment

A three-part security engagement for a fictional college that had suffered leaked health records, altered grades, and a ransomware payment. Completed for my Ethical Hacking class at Marian University, Fall 2026.

## What I did
1. **Engagement plan:** Ranked the college's threats, mapped its sensitive data to compliance requirements, and set the scope and rules for a penetration test.
2. **Technical assessment:** Analyzed Zenmap and Nessus scans of a faculty laptop and ranked the risks.
3. **Board briefing:** Turned both reports into a nine-slide presentation for a non-technical board.

## Key findings
| Finding | Why it matters |
| --- | --- |
| SMB signing not required, with port 445 open | Grades and financial aid files could be altered in transit and appear to come from the professor |
| The two scans disagreed on the Windows version | The laptop's patch status is unknown, so it can't be called safe |
| Ports 135, 139, and 5357 reachable | They give an attacker remote services to target and information for planning an attack |

## What I recommended
**This week**
- Require SMB signing through Group Policy.
- Block incoming connections on ports 139, 445, and 5357.
- Limit port 135 to IT's management computers.
- Confirm the Windows version and install updates.

**Within 30 days**
- Run a credentialed Nessus scan, then repeat it monthly.
- Move to centrally managed endpoint protection.
- Add multifactor sign-in to the grade, financial aid, and donor systems.

## Tools and frameworks
Zenmap (Nmap), Nessus, MITRE ATT&CK, NIST SP 800-115, NIST SP 800-37, NIST SP 800-171, FERPA, HIPAA

## What I learned
- Scan results need to be validated before they are treated as evidence of security.
- Technical recommendations are more effective when tied to what leadership needs to protect, such as student records.

*Aim Higher College is fictional and this was a simulated exercise.*
