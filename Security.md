# Security

- Identity at the edge: Cognito user pool with operator created users, optional or mandatory TOTP, eight hour sessions, sign in enforced by the load balancer on every listener, AWS WAF with a rate limit and managed rule groups, HTTPS only.
- Identity between services: STS signed caller tokens verified by the tool servers and the API; role allowlists; agent only API routes stay IAM only.
- Least privilege: one IAM role per runtime and per task, a Bedrock allowlist limited to first party models, a deploy role that requires MFA, an operator role for tooling; root credentials are refused by the scripts.
- Network: agents in subnets with no NAT route, interface endpoints for every AWS service they use, tool servers reachable only through the gateway, HTTPS on the internal load balancer with a CA the agents trust through SSM.
- Data: encrypted personal data columns, monthly password rotation, operator run re key, append only audit log, access logs on the load balancers and the archive.
- Model safety: one guardrail on every call, a policy check on every report, untrusted content wrapping for external text.
- Supply chain: pinned dependencies, cdk-nag with every suppression justified in code.

Full text: [docs/SECURITY.md](https://github.com/techwithshadab/argus/blob/main/docs/SECURITY.md) and the audit [docs/AUDIT.md](https://github.com/techwithshadab/argus/blob/main/docs/AUDIT.md).
