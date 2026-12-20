<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Saina Kakkar. Security and privacy engineering, Cal Poly SLO, B.S. Computer Science, December 2027." src="assets/banner-light.svg" width="100%">
</picture>

I am a CS student at Cal Poly San Luis Obispo, graduating December 2027. I build detection and static analysis tools for leaked credentials, insecure Python, SSH brute force and poisoned AI agent tools.

Most of my projects are about the moment the tool itself goes wrong. A secret scanner should not print the secret it found. A crisis detector should say it is down instead of answering "no risk". So in my repos the failure modes are the tested part.

**Looking for:** Summer 2027 internships in security, privacy engineering and AI security.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/sainakakkar2006/mcpscan"><img src="assets/card-mcpscan.svg" alt="mcpscan output on a poisoned MCP manifest: risk score 100 of 100, 16 findings" width="100%"></a>
      <br><b><a href="https://github.com/sainakakkar2006/mcpscan">mcpscan</a></b><br>
      <sub>Scans MCP server manifests for tool poisoning, over-broad scopes and exfiltration paths before an agent trusts them.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/sainakakkar2006/security-code-checker"><img src="assets/card-security-code-checker.svg" alt="security-code-checker warning for a SQL injection on line 8, with a plain English fix" width="100%"></a>
      <br><b><a href="https://github.com/sainakakkar2006/security-code-checker">security-code-checker</a></b><br>
      <sub>Static analyzer that explains security mistakes to beginner programmers. Built in a CSC 400 independent study, now being adopted into Cal Poly's core curriculum.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/sainakakkar2006/pii-secret-scanner"><img src="assets/card-pii-secret-scanner.svg" alt="pii-secret-scanner finds an AWS access key, prints it masked, and exits with code 1" width="100%"></a>
      <br><b><a href="https://github.com/sainakakkar2006/pii-secret-scanner">pii-secret-scanner</a></b><br>
      <sub>CI gate for API keys, tokens and private keys, plus SSNs and card numbers with <code>--pii</code>. Fails the build on any finding.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/sainakakkar2006/access-audit-api"><img src="assets/card-logguard.svg" alt="LogGuard timeline: IP 203.0.113.4 fails three SSH logins, then logs in as root, and LogGuard flags it" width="100%"></a>
      <br><b><a href="https://github.com/sainakakkar2006/access-audit-api">LogGuard</a></b><br>
      <sub>Reads raw <code>sshd</code> auth logs and ranks attacking IPs. Runs as a CLI or a Dockerized FastAPI service.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/sainakakkar2006/harbor"><img src="assets/card-harbor.svg" alt="Harbor decision flow: model answers, else keyword screen; if the screen finds nothing it returns 503 instead of no risk" width="100%"></a>
      <br><b><a href="https://github.com/sainakakkar2006/harbor">harbor</a></b><br>
      <sub>Crisis-safety and California SB 243 compliance API for AI chat apps.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/sainakakkar2006/researchpilot"><img src="assets/card-researchpilot.svg" alt="researchpilot trace: the fact-checker flags an unsupported claim, the agent re-researches, then accepts it" width="100%"></a>
      <br><b><a href="https://github.com/sainakakkar2006/researchpilot">researchpilot</a></b><br>
      <sub>Four-agent research pipeline on Gemini. A critic agent flags unsupported claims, and the code decides when to retry.</sub>
    </td>
  </tr>
</table>

Also: [ai-code-eval-harness](https://github.com/sainakakkar2006/ai-code-eval-harness) grades Python submissions. Each one runs in its own temp folder and subprocess with a timeout, and the report gives pass, fail, error and skip counts from pytest.

## Open source

Merged:

- [microsoft/PyRIT #4843](https://github.com/microsoft/PyRIT/pull/4843): the credential leak scorer now detects credential labels written in quotes.
- [Samsung/CredSweeper #1049](https://github.com/Samsung/CredSweeper/pull/1049): fixed the GitHub token checksum check for checksums with leading zeros.
- [bytedance/deer-flow #9156](https://github.com/bytedance/deer-flow/pull/9156): card numbers written in 4-6-5 and 4-6-4 groups are now redacted.
- [awslabs/mcp #5250](https://github.com/awslabs/mcp/pull/5250): the document loader server rejects files that do not match the `file_type` asked for.
- [postmanlabs/httpbin #771](https://github.com/postmanlabs/httpbin/pull/771): `/range` returns a 400 on a bad duration and caps it at 10 seconds.
- [CrowdStrike/falconpy #1542](https://github.com/CrowdStrike/falconpy/pull/1542), [IBM/py-to-proto #78](https://github.com/IBM/py-to-proto/pull/78), [wwgrainger/tritonserver-buildkit #14](https://github.com/wwgrainger/tritonserver-buildkit/pull/14).

In review at Meta PurpleLlama, Cisco mcp-scanner and skill-scanner, Semgrep rules and AWS MCP servers.

## Building now

- [contextcanary](https://github.com/sainakakkar2006/contextcanary): checks what desktop AI apps send against what their privacy docs promise, using fake canary values.
- [mcp-server-security-regressions](https://github.com/sainakakkar2006/mcp-server-security-regressions): tests that the disclosed security fixes in the MCP reference servers still hold.

## Experience

- **Student Assistant, Cal Poly ITS Infrastructure Operations** (2026 to now). I sanitize Wi-Fi access points before they are surplused and audit Ethernet port settings across campus.
- **Research Assistant, Cal Poly Trauma-Informed Computing** (2025 to 2026). Qualitative findings for a cybersecurity and privacy study with two faculty members.
- **Privacy Engineering Intern, Ramsun Network** (2022). Traced personal data across 12 microservices and cut traceable PII in production logs by 40%.
- Lead author of *Privacy in a Pandemic* (IJNRD, 2023). Founder of TeenCyberShield, a youth digital-safety initiative that has reached 15,000+ students.

<sub>Python, FastAPI, pytest, Docker, GitHub Actions, Gemini API</sub>

[LinkedIn](https://www.linkedin.com/in/saina-kakkar) · sainakakkar2006@gmail.com 