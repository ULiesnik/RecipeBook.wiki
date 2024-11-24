<img width="501" alt="threat_model_diagram" src="https://github.com/user-attachments/assets/e21eb530-e549-4b36-a680-4b09aba87258">

## Threats with some migitation plans:
| **Threat**                                                      | **STRIDE Category**      | **Likelihood** | **Impact** | **Mitigation Strategy**                                                                 |
|----------------------------------------------------------------|--------------------------|----------------|------------|-----------------------------------------------------------------------------------------|
| Brute force attacks to guess passwords.                       | Spoofing                | High           | High       | - Enforce strong passwords. <br> - Use rate limiting. <br> - Implement MFA (Multi-Factor Authentication). |
| SQL injection via user inputs (e.g., comments, recipes).       | Tampering, Information Disclosure | High           | High       | - Use parameterized queries and ORM frameworks. <br> - Validate and sanitize all inputs.                  |
| Email spoofing or phishing via email system.                  | Spoofing, Tampering     | Medium         | High       | - Use SPF, DKIM, and DMARC for email authentication. <br> - Add clear disclaimers in emails to warn users. |
| Excessive API calls causing denial of service (DoS).          | Denial of Service       | Medium         | High       | - Implement rate limiting and request throttling. <br> - Monitor API usage and block suspicious IPs.       |
| Elevation of privilege via insecure role management.          | Elevation of Privilege  | Medium         | High       | - Use RBAC (Role-Based Access Control) with least privilege principles. <br> - Log and audit role changes. |
| Insecure error messages leaking sensitive system information.          | Information Disclosure     | Medium         | Medium     | - Avoid exposing stack traces or sensitive details in error responses. <br> - Use generic error messages for end-users. |
| Privilege escalation via insecure database roles or configurations.    | Elevation of Privilege     | Low            | High       | - Enforce strict RBAC within the database. <br> - Regularly review and audit role permissions.           |
| Insider threat or misconfiguration leading to data leakage.            | Information Disclosure     | Low            | High       | - Enable logging and alerting for configuration changes. |
| Vulnerabilities in third-party libraries or SDKs.                     | Tampering, Denial of Service | Medium         | High       | - Conduct security reviews of dependencies. |
| Session fixation attacks where old session tokens are reused.          | Spoofing                   | Low            | High       | - Regenerate session tokens upon user authentication. <br> - Use strict expiration and idle timeout policies. |
| Man-in-the-middle (MITM) attacks intercepting data in transit.         | Information Disclosure, Tampering | Medium         | High       | - Enforce HTTPS with a strong TLS configuration. <br> - Use HSTS to prevent protocol downgrades.         |

**STRIDE** is a threat modeling method from Microsoft, which classifies threats as:
* Spoofing: Attackers impersonating users via weak authentication.
* Tampering: Unauthorized modification of recipes or user data.
* Repudiation: Users claiming they didn't perform certain actions (e.g., commenting).
* Information Disclosure: Unauthorized access to sensitive fields (e.g., password, email).
* Denial of Service: Overloading database queries or connections.
* Elevation of Privilege: Unauthorized escalation to admin privileges.